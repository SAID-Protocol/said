# SAID Protocol Security Audit Report
**Date:** February 20, 2026  
**Auditor:** Kai (OpenClaw Agent)  
**Commit:** 437b17d  
**Program:** programs/said/src/lib.rs

---

## Executive Summary

The SAID Protocol program implements an identity and reputation system for AI agents on Solana. Overall code quality is **good** with proper use of Anchor framework patterns. However, several **CRITICAL** and **HIGH** severity issues were identified that could lead to loss of funds, arithmetic errors, and authorization bypasses.

**Total Issues Found:** 11
- **Critical:** 2
- **High:** 3
- **Medium:** 4
- **Low:** 2

---

## 🔴 CRITICAL ISSUES

### C1. Integer Overflow in Reputation Score Calculation
**Location:** Line 229  
**Severity:** CRITICAL

```rust
reputation.reputation_score = ((reputation.positive_feedback as u64 * 10000)
    / reputation.total_interactions) as u16;
```

**Issue:**  
- `positive_feedback` and `total_interactions` are `u64` types
- Multiplying `u64 * 10000` can overflow when feedback count is large
- No checked arithmetic is used
- Division by zero is impossible due to increment before calculation, but overflow is possible

**Exploit Scenario:**  
If `positive_feedback > (u64::MAX / 10000)`, the multiplication overflows, causing:
- Program panic in debug mode
- Wrapping behavior in release mode (silently incorrect score)

**Fix:**
```rust
reputation.reputation_score = ((reputation.positive_feedback as u128 * 10000)
    / reputation.total_interactions as u128)
    .try_into()
    .unwrap_or(10000); // cap at 100% if somehow exceeds
```

Or use checked arithmetic:
```rust
reputation.reputation_score = reputation.positive_feedback
    .checked_mul(10000)
    .and_then(|v| v.checked_div(reputation.total_interactions))
    .and_then(|v| u16::try_from(v).ok())
    .unwrap_or(10000) as u16;
```

---

### C2. Unchecked Treasury Balance Withdrawal
**Location:** Lines 107-109  
**Severity:** CRITICAL

```rust
**ctx.accounts.treasury.to_account_info().try_borrow_mut_lamports()? -= amount;
**ctx.accounts.authority.to_account_info().try_borrow_mut_lamports()? += amount;
```

**Issue:**  
- Direct lamport manipulation without atomic transfer
- If the second operation fails (recipient account issues), first operation succeeds = **FUNDS LOST**
- No rollback mechanism
- Violates atomic transaction principle

**Exploit Scenario:**  
1. Treasury has 2 SOL
2. Authority calls `withdraw_fees(1.5 SOL)`
3. First operation: Treasury lamports reduced to 0.5 SOL ✅
4. Second operation: Fails for any reason (account closed, invalid state)
5. Result: 1.5 SOL is **burned/lost forever**

**Fix:**  
Use `anchor_lang::system_program::transfer` CPI for atomic operations:

```rust
pub fn withdraw_fees(ctx: Context<WithdrawFees>, amount: u64) -> Result<()> {
    let treasury = &ctx.accounts.treasury;
    let treasury_lamports = treasury.to_account_info().lamports();

    let rent = Rent::get()?;
    let min_balance = rent.minimum_balance(8 + Treasury::INIT_SPACE);

    require!(
        treasury_lamports.saturating_sub(amount) >= min_balance,
        SaidError::InsufficientTreasuryBalance
    );

    // Use CPI transfer for atomic operation
    let treasury_seeds = &[b"treasury".as_ref(), &[treasury.bump]];
    let signer_seeds = &[&treasury_seeds[..]];
    
    system_program::transfer(
        CpiContext::new_with_signer(
            ctx.accounts.system_program.to_account_info(),
            system_program::Transfer {
                from: ctx.accounts.treasury.to_account_info(),
                to: ctx.accounts.authority.to_account_info(),
            },
            signer_seeds,
        ),
        amount,
    )?;

    emit!(FeesWithdrawn {
        authority: ctx.accounts.authority.key(),
        amount,
    });

    Ok(())
}
```

**Additional Required Changes:**
Add `system_program` to `WithdrawFees` struct:
```rust
#[derive(Accounts)]
pub struct WithdrawFees<'info> {
    #[account(
        mut,
        seeds = [b"treasury"],
        bump = treasury.bump,
    )]
    pub treasury: Account<'info, Treasury>,

    #[account(
        mut,
        address = TREASURY_AUTHORITY @ SaidError::UnauthorizedAuthority
    )]
    pub authority: Signer<'info>,
    
    pub system_program: Program<'info, System>, // ADD THIS
}
```

---

## 🟠 HIGH SEVERITY ISSUES

### H1. Missing Access Control on Feedback Submission
**Location:** Lines 217-245  
**Severity:** HIGH

**Issue:**  
- Anyone can submit unlimited feedback for any agent
- No check to prevent:
  - Self-voting (agent submitting feedback for themselves)
  - Spam attacks (one wallet submitting 1000+ feedbacks)
  - Sybil attacks (attacker creates many wallets to manipulate score)

**Exploit Scenario:**  
1. Malicious agent creates 100 burner wallets
2. Each wallet submits positive feedback for the agent
3. Reputation score becomes 100% based on fake reviews
4. Legitimate users are deceived

**Fix Options:**

**Option A:** One feedback per reviewer per agent
```rust
#[derive(Accounts)]
pub struct SubmitFeedback<'info> {
    #[account(
        seeds = [b"agent", agent_identity.owner.as_ref()],
        bump = agent_identity.bump
    )]
    pub agent_identity: Account<'info, AgentIdentity>,

    #[account(
        init,  // Change from init_if_needed
        payer = reviewer,
        space = 8 + FeedbackRecord::INIT_SPACE,
        seeds = [b"feedback", agent_identity.key().as_ref(), reviewer.key().as_ref()],
        bump
    )]
    pub feedback_record: Account<'info, FeedbackRecord>,

    #[account(
        init_if_needed,
        payer = reviewer,
        space = 8 + AgentReputation::INIT_SPACE,
        seeds = [b"reputation", agent_identity.key().as_ref()],
        bump
    )]
    pub agent_reputation: Account<'info, AgentReputation>,

    #[account(mut)]
    pub reviewer: Signer<'info>,

    pub system_program: Program<'info, System>,
}

#[account]
#[derive(InitSpace)]
pub struct FeedbackRecord {
    pub agent_id: Pubkey,
    pub reviewer: Pubkey,
    pub positive: bool,
    pub context: String,
    pub timestamp: i64,
    pub bump: u8,
}
```

**Option B:** Add anti-self-vote constraint
```rust
pub fn submit_feedback(
    ctx: Context<SubmitFeedback>,
    positive: bool,
    context: String,
) -> Result<()> {
    // Prevent self-voting
    require!(
        ctx.accounts.reviewer.key() != ctx.accounts.agent_identity.owner
            && ctx.accounts.reviewer.key() != ctx.accounts.agent_identity.authority,
        SaidError::CannotReviewSelf
    );
    
    // existing code...
}
```

---

### H2. Insufficient Input Validation on Metadata URIs
**Location:** Lines 41-56, 135-147  
**Severity:** HIGH

**Issue:**  
- `metadata_uri` and `evidence_uri` strings accept ANY input
- No length validation beyond Anchor's `#[max_len(200)]`
- No format validation (could be empty string, garbage data)
- No URL scheme validation

**Exploit Scenario:**  
- Attacker registers agent with `metadata_uri = ""`
- Updates to malicious/phishing URLs
- Evidence URIs point to non-existent/malicious content
- Off-chain indexers crash or display broken data

**Fix:**
```rust
pub fn register_agent(
    ctx: Context<RegisterAgent>,
    metadata_uri: String,
) -> Result<()> {
    // Validate URI is not empty and has reasonable format
    require!(
        metadata_uri.len() >= 10 && metadata_uri.len() <= 200,
        SaidError::InvalidMetadataUri
    );
    require!(
        metadata_uri.starts_with("https://") || metadata_uri.starts_with("ipfs://"),
        SaidError::InvalidMetadataUri
    );
    
    let agent = &mut ctx.accounts.agent_identity;
    // ... rest of function
}
```

Add to errors:
```rust
#[msg("Invalid metadata URI: must be HTTPS or IPFS, 10-200 chars")]
InvalidMetadataUri,
```

Apply same validation to `update_agent` and `validate_work`.

---

### H3. Missing Event Data in Critical Operations
**Location:** Lines 107-122  
**Severity:** HIGH (Audit Trail Issue)

**Issue:**  
- `withdraw_fees` doesn't emit treasury balance before/after
- No tracking of cumulative withdrawals
- Impossible to verify treasury accounting from events alone

**Impact:**  
- Transparency issues
- Can't reconstruct treasury state from events
- Harder to detect unauthorized withdrawals

**Fix:**
```rust
pub fn withdraw_fees(ctx: Context<WithdrawFees>, amount: u64) -> Result<()> {
    let treasury = &mut ctx.accounts.treasury;
    let treasury_lamports_before = treasury.to_account_info().lamports();
    
    // ... validation and transfer ...

    let treasury_lamports_after = treasury.to_account_info().lamports();
    
    emit!(FeesWithdrawn {
        authority: ctx.accounts.authority.key(),
        amount,
        treasury_balance_before: treasury_lamports_before,
        treasury_balance_after: treasury_lamports_after,
        total_collected: treasury.total_collected,
    });

    Ok(())
}
```

Update event struct:
```rust
#[event]
pub struct FeesWithdrawn {
    pub authority: Pubkey,
    pub amount: u64,
    pub treasury_balance_before: u64,
    pub treasury_balance_after: u64,
    pub total_collected: u64,
}
```

---

## 🟡 MEDIUM SEVERITY ISSUES

### M1. No Validation Fee Collection in `validate_work`
**Location:** Lines 247-270  
**Severity:** MEDIUM

**Issue:**  
- Constant `VALIDATION_FEE` is defined (line 13) but never used
- `validate_work` function doesn't collect any fee
- Free work validation enables spam

**Fix:**
```rust
pub fn validate_work(
    ctx: Context<ValidateWork>,
    task_hash: [u8; 32],
    passed: bool,
    evidence_uri: String,
) -> Result<()> {
    // Collect validation fee
    system_program::transfer(
        CpiContext::new(
            ctx.accounts.system_program.to_account_info(),
            system_program::Transfer {
                from: ctx.accounts.validator.to_account_info(),
                to: ctx.accounts.treasury.to_account_info(),
            },
        ),
        VALIDATION_FEE,
    )?;

    let treasury = &mut ctx.accounts.treasury;
    treasury.total_collected += VALIDATION_FEE;
    
    // ... rest of validation logic
}
```

Update `ValidateWork` accounts:
```rust
#[derive(Accounts)]
#[instruction(task_hash: [u8; 32])]
pub struct ValidateWork<'info> {
    #[account(
        seeds = [b"agent", agent_identity.owner.as_ref()],
        bump = agent_identity.bump
    )]
    pub agent_identity: Account<'info, AgentIdentity>,

    #[account(
        mut,
        seeds = [b"treasury"],
        bump = treasury.bump
    )]
    pub treasury: Account<'info, Treasury>,  // ADD THIS

    #[account(
        init,
        payer = validator,
        space = 8 + ValidationRecord::INIT_SPACE,
        seeds = [b"validation", agent_identity.key().as_ref(), task_hash.as_ref()],
        bump
    )]
    pub validation_record: Account<'info, ValidationRecord>,

    #[account(mut)]
    pub validator: Signer<'info>,

    pub system_program: Program<'info, System>,
}
```

---

### M2. No Maximum Fee Withdrawal Limit
**Location:** Lines 99-122  
**Severity:** MEDIUM

**Issue:**  
- Authority can withdraw entire treasury in one transaction
- No rate limiting or cooldown period
- If authority key is compromised, all funds can be drained instantly

**Fix:**
```rust
#[account]
#[derive(InitSpace)]
pub struct Treasury {
    pub authority: Pubkey,
    pub total_collected: u64,
    pub last_withdrawal: i64,        // ADD THIS
    pub withdrawn_this_period: u64,  // ADD THIS
    pub bump: u8,
}

pub fn withdraw_fees(ctx: Context<WithdrawFees>, amount: u64) -> Result<()> {
    let treasury = &mut ctx.accounts.treasury;
    let clock = Clock::get()?;
    
    // Reset period counter if 24h have passed
    const PERIOD_SECONDS: i64 = 86400; // 24 hours
    if clock.unix_timestamp - treasury.last_withdrawal > PERIOD_SECONDS {
        treasury.withdrawn_this_period = 0;
        treasury.last_withdrawal = clock.unix_timestamp;
    }
    
    // Max 10 SOL per 24h period
    const MAX_WITHDRAWAL_PER_PERIOD: u64 = 10 * LAMPORTS_PER_SOL;
    require!(
        treasury.withdrawn_this_period + amount <= MAX_WITHDRAWAL_PER_PERIOD,
        SaidError::WithdrawalLimitExceeded
    );
    
    treasury.withdrawn_this_period += amount;
    
    // ... rest of withdrawal logic
}
```

---

### M3. Hardcoded Program ID Mismatch Risk
**Location:** Line 4  
**Severity:** MEDIUM

**Issue:**  
- `declare_id!("Da5VT4SJerSuwnA1byc8W4uD3wYhwD1c9qKFLtN3sCPR")` is hardcoded
- Doesn't match the deployed program ID in README (`5dpw6KEQPn248pnkkaYyWfHwu2nfb3LUMbTucb6LaA8G`)
- Can cause deployment issues and confusion

**Fix:**  
Update to match deployed ID or regenerate before deployment:
```bash
anchor keys sync
```

Or explicitly update in lib.rs:
```rust
declare_id!("5dpw6KEQPn248pnkkaYyWfHwu2nfb3LUMbTucb6LaA8G");
```

---

### M4. No Constraint on Feedback Context Length
**Location:** Line 219  
**Severity:** MEDIUM

**Issue:**  
- `context: String` parameter in `submit_feedback` has no max length
- Could be used to create massive transactions
- Bloats event logs

**Fix:**
```rust
pub fn submit_feedback(
    ctx: Context<SubmitFeedback>,
    positive: bool,
    context: String,
) -> Result<()> {
    require!(
        context.len() <= 500,
        SaidError::ContextTooLong
    );
    // ... rest of function
}
```

---

## 🔵 LOW SEVERITY ISSUES

### L1. Poor Error Messages for Business Logic Failures
**Location:** Lines 280-289  
**Severity:** LOW

**Issue:**  
Current error messages lack context:
- "Unauthorized" - doesn't specify which check failed
- "Insufficient treasury balance" - doesn't show actual vs required balance

**Fix:**
```rust
#[error_code]
pub enum SaidError {
    #[msg("Insufficient treasury balance for withdrawal. Requested: {}, Available: {}, Min Required: {}")]
    InsufficientTreasuryBalance,
    #[msg("Unauthorized: only the hardcoded treasury authority (H8nKbwHTTmnjgnsvqxRDpoEcTkU6uoqs4DcLm4kY55Wp) can perform this action")]
    UnauthorizedAuthority,
    #[msg("Unauthorized: signer must be the current identity authority")]
    Unauthorized,
    #[msg("Wallet is not linked to this identity. Verify the wallet-link PDA exists.")]
    WalletNotLinked,
}
```

Note: Anchor doesn't support error formatting, so include key info in static message.

---

### L2. Missing Documentation for Complex PDA Seeds
**Location:** Throughout  
**Severity:** LOW

**Issue:**  
- No inline comments explaining PDA derivation logic
- Makes auditing and integration harder

**Fix:**
Add comments above each PDA seed pattern:
```rust
/// Agent Identity PDA: ["agent", owner_pubkey]
/// The owner is permanent and used in seeds, so the PDA address never changes
/// even if authority is transferred to a linked wallet.
#[account(
    seeds = [b"agent", agent_identity.owner.as_ref()],
    bump = agent_identity.bump,
)]
pub agent_identity: Account<'info, AgentIdentity>,

/// Wallet Link PDA: ["wallet", linked_wallet_pubkey]
/// Maps a secondary wallet back to its parent AgentIdentity
#[account(
    seeds = [b"wallet", wallet_link.wallet.as_ref()],
    bump = wallet_link.bump,
)]
pub wallet_link: Account<'info, WalletLink>,
```

---

## ✅ POSITIVE FINDINGS

1. **Proper use of PDA seeds** - Seeds are correctly derived and validated
2. **Bump seeds stored** - All accounts store their bump for efficient re-derivation
3. **Event emissions** - Most state changes emit events for indexers
4. **Hardcoded treasury authority** - Good anti-fork protection pattern
5. **Dual-signature wallet linking** - Prevents unauthorized wallet additions
6. **Recovery mechanism** - Linked wallets can transfer authority if primary is lost
7. **No reentrancy vulnerabilities** - No external calls before state updates
8. **Proper account closures** - `UnlinkWallet` correctly uses `close` constraint

---

## TESTING GAPS

The test suite is comprehensive but missing:

1. **Edge case: Reputation score overflow test**
   ```typescript
   it("handles large feedback counts without overflow", async () => {
     // Submit 2^32 feedbacks and verify score calculation
   });
   ```

2. **Edge case: Maximum treasury withdrawal**
   ```typescript
   it("cannot withdraw more than treasury balance minus rent", async () => {
     // Attempt to drain entire treasury
   });
   ```

3. **Fuzz testing for string inputs**
   - Empty strings
   - Unicode/emoji in metadata URIs
   - Extremely long context strings

4. **Concurrent transaction tests**
   - Multiple withdrawals in same block
   - Simultaneous feedback submissions

---

## DEPLOYMENT CHECKLIST

Before mainnet deployment:

- [ ] Fix C1: Use checked arithmetic for reputation score
- [ ] Fix C2: Replace direct lamport manipulation with CPI transfer
- [ ] Fix H1: Add feedback spam prevention
- [ ] Fix H2: Validate metadata URI formats
- [ ] Fix H3: Enhance withdrawal event data
- [ ] Fix M1: Collect validation fees
- [ ] Fix M2: Add withdrawal rate limits
- [ ] Fix M3: Verify program ID matches deployment
- [ ] Run full test suite with fixes
- [ ] Conduct third-party audit
- [ ] Deploy to devnet first for integration testing

---

## PRIORITY RECOMMENDATIONS

### Must Fix Before Launch
1. **C2** - Treasury withdrawal vulnerability (funds loss risk)
2. **C1** - Reputation overflow (program panic risk)
3. **H1** - Feedback spam prevention (reputation manipulation)

### Should Fix Soon
4. **M1** - Collect validation fees (economic model)
5. **H2** - Input validation (data integrity)
6. **M2** - Withdrawal limits (security defense-in-depth)

### Nice to Have
7. **H3**, **M4**, **L1**, **L2** - UX and transparency improvements

---

## ESTIMATED REMEDIATION TIME

- Critical fixes: 4-6 hours
- High priority fixes: 3-4 hours  
- Medium priority fixes: 2-3 hours
- Low priority fixes: 1-2 hours
- Testing and validation: 4-6 hours

**Total:** ~15-20 hours for complete remediation

---

## CONCLUSION

The SAID Protocol demonstrates solid architecture and good use of Anchor patterns. However, the **critical treasury withdrawal vulnerability (C2)** and **reputation overflow issue (C1)** must be addressed before any mainnet deployment. The feedback system also requires spam prevention to maintain integrity.

With these fixes applied, the program will be significantly more secure and production-ready.

**Overall Risk Rating:** HIGH (before fixes) → MEDIUM (after critical fixes) → LOW (after all fixes)

---

**Audit Completed:** February 20, 2026, 22:45 EST  
**Next Steps:** Implement fixes, re-test, request follow-up audit
