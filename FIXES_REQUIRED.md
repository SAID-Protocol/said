# SAID Protocol - Quick Fix Guide

## Critical Fixes (DO FIRST)

### Fix 1: Treasury Withdrawal - Replace Direct Lamport Manipulation
**File:** `programs/said/src/lib.rs`  
**Lines:** 99-122

**Current Code (UNSAFE):**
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

    **ctx.accounts.treasury.to_account_info().try_borrow_mut_lamports()? -= amount;
    **ctx.accounts.authority.to_account_info().try_borrow_mut_lamports()? += amount;

    emit!(FeesWithdrawn {
        authority: ctx.accounts.authority.key(),
        amount,
    });

    Ok(())
}
```

**Replace With:**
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

**Also Update WithdrawFees Struct (Line ~420):**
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
    
    pub system_program: Program<'info, System>, // ADD THIS LINE
}
```

---

### Fix 2: Reputation Score Overflow
**File:** `programs/said/src/lib.rs`  
**Lines:** 228-230

**Current Code (VULNERABLE):**
```rust
reputation.reputation_score = ((reputation.positive_feedback as u64 * 10000)
    / reputation.total_interactions) as u16;
```

**Replace With:**
```rust
// Use u128 to prevent overflow, then safely cast back
reputation.reputation_score = ((reputation.positive_feedback as u128 * 10000)
    / reputation.total_interactions as u128)
    .try_into()
    .unwrap_or(10000) as u16; // Cap at 100% if overflow
```

---

## High Priority Fixes

### Fix 3: Prevent Feedback Spam
**File:** `programs/said/src/lib.rs`  
**Line:** 219

**Add Constraint to Prevent Self-Voting:**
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
    
    // Limit context length
    require!(
        context.len() <= 500,
        SaidError::ContextTooLong
    );
    
    let reputation = &mut ctx.accounts.agent_reputation;
    
    // ... rest of existing code
}
```

**Add to Error Enum (Line ~286):**
```rust
#[error_code]
pub enum SaidError {
    // ... existing errors
    #[msg("Cannot submit feedback for your own agent identity")]
    CannotReviewSelf,
    #[msg("Feedback context must be 500 characters or less")]
    ContextTooLong,
}
```

---

### Fix 4: Validate Metadata URIs
**File:** `programs/said/src/lib.rs`  
**Lines:** 41 (register_agent) and 135 (update_agent)

**Add Validation Function:**
```rust
// Add this helper function near the top of the program module
fn validate_uri(uri: &str) -> Result<()> {
    require!(
        uri.len() >= 10 && uri.len() <= 200,
        SaidError::InvalidMetadataUri
    );
    require!(
        uri.starts_with("https://") || uri.starts_with("ipfs://") || uri.starts_with("ar://"),
        SaidError::InvalidMetadataUri
    );
    Ok(())
}
```

**Update register_agent:**
```rust
pub fn register_agent(
    ctx: Context<RegisterAgent>,
    metadata_uri: String,
) -> Result<()> {
    validate_uri(&metadata_uri)?;
    
    let agent = &mut ctx.accounts.agent_identity;
    // ... rest of function
}
```

**Update update_agent:**
```rust
pub fn update_agent(
    ctx: Context<UpdateAgent>,
    new_metadata_uri: String,
) -> Result<()> {
    validate_uri(&new_metadata_uri)?;
    
    let agent = &mut ctx.accounts.agent_identity;
    // ... rest of function
}
```

**Update validate_work:**
```rust
pub fn validate_work(
    ctx: Context<ValidateWork>,
    task_hash: [u8; 32],
    passed: bool,
    evidence_uri: String,
) -> Result<()> {
    validate_uri(&evidence_uri)?;
    
    let validation = &mut ctx.accounts.validation_record;
    // ... rest of function
}
```

**Add to Error Enum:**
```rust
#[msg("Invalid URI: must be HTTPS/IPFS/Arweave, 10-200 chars")]
InvalidMetadataUri,
```

---

## Medium Priority Fixes

### Fix 5: Collect Validation Fees
**File:** `programs/said/src/lib.rs`  
**Lines:** 247-270

**Update validate_work Function:**
```rust
pub fn validate_work(
    ctx: Context<ValidateWork>,
    task_hash: [u8; 32],
    passed: bool,
    evidence_uri: String,
) -> Result<()> {
    validate_uri(&evidence_uri)?;
    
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
    
    let validation = &mut ctx.accounts.validation_record;
    validation.agent_id = ctx.accounts.agent_identity.key();
    validation.validator = ctx.accounts.validator.key();
    validation.task_hash = task_hash;
    validation.passed = passed;
    validation.evidence_uri = evidence_uri.clone();
    validation.timestamp = Clock::get()?.unix_timestamp;
    validation.bump = ctx.bumps.validation_record;

    emit!(WorkValidated {
        agent_id: validation.agent_id,
        validator: validation.validator,
        task_hash,
        passed,
        evidence_uri,
    });

    Ok(())
}
```

**Update ValidateWork Struct (Line ~500):**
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

### Fix 6: Verify Program ID
**File:** `programs/said/src/lib.rs`  
**Line:** 4

**Current:**
```rust
declare_id!("Da5VT4SJerSuwnA1byc8W4uD3wYhwD1c9qKFLtN3sCPR");
```

**If deployed ID is different, update to:**
```rust
declare_id!("5dpw6KEQPn248pnkkaYyWfHwu2nfb3LUMbTucb6LaA8G");
```

Or run:
```bash
anchor keys sync
```

---

## Testing After Fixes

**Run Full Test Suite:**
```bash
cd /Users/callum/clawd/said-audit
anchor test
```

**Expected Results:**
- All existing tests should still pass
- Add new tests for:
  - Self-voting prevention
  - URI validation (invalid formats should fail)
  - Validation fee collection
  - Large reputation score calculations

---

## Deployment Sequence

1. ✅ Apply all critical fixes (Fix 1 & 2)
2. ✅ Apply high priority fixes (Fix 3 & 4)
3. ✅ Run `anchor test` - verify all pass
4. ✅ Apply medium priority fixes (Fix 5 & 6)
5. ✅ Run `anchor test` again
6. ✅ Deploy to devnet
7. ✅ Test on devnet with real wallets
8. ✅ Request third-party audit
9. ✅ Deploy to mainnet

---

## Files Modified Summary

| File | Lines Changed | Fixes Applied |
|------|---------------|---------------|
| `lib.rs` | ~100-122 | Withdraw fees (C2) |
| `lib.rs` | ~228-230 | Reputation overflow (C1) |
| `lib.rs` | ~219 | Feedback spam (H1) |
| `lib.rs` | ~41, 135, 247 | URI validation (H2) |
| `lib.rs` | ~247-270 | Validation fees (M1) |
| `lib.rs` | ~4 | Program ID (M3) |
| `lib.rs` | ~286-290 | New error codes |
| `lib.rs` | ~420, 500 | Account struct updates |

**Total Code Changes:** ~150 lines modified/added
**Estimated Time:** 6-8 hours including testing

---

**Priority Order:**
1. C2 (Treasury) - 2 hours
2. C1 (Overflow) - 30 mins
3. H1 (Feedback) - 1.5 hours
4. H2 (URIs) - 1 hour
5. M1 (Fees) - 1 hour
6. M3 (Program ID) - 5 mins
7. Testing - 2-3 hours
