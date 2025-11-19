# Git Strategy - Visual Summary

## Quick Reference: Where to Branch From

```
Team Adastra:    git checkout staging → create feature branch
Team Markytech:  git checkout dev     → create feature branch
```

**Why the difference?**
- Adastra skips dev, so they start from staging
- Markytech uses dev, so they start from dev

---

## The Setup

```
┌─────────────────────────────────────────────────────────┐
│                    ENVIRONMENTS                          │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  Dev Environment  ──────► TEAM MARKYTECH ONLY           │
│                          (incomplete features OK)        │
│                                                          │
│  Stage Environment ────► BOTH TEAMS                      │
│                          (complete features only)        │
│                                                          │
│  Prod Environment ─────► BOTH TEAMS                      │
│                          (production ready)              │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

## Team Adastra Flow (Fast & Simple)

**Starting Point:** Create branch from `staging`

```
git checkout staging
git checkout -b feature/adastra/my-feature

Local Development
      │
      │ (test locally)
      ▼
feature/adastra
 (from staging)
      │
      │ PR + Review
      ▼
   STAGING ───► Stage Environment
      │
      │ PR + Review  
      ▼
    PROD ─────► Production
```

**Key:** 
- ✅ Create feature branch from `staging`
- ✅ Adastra SKIPS dev entirely
- ✅ Must test thoroughly locally

## Team Markytech Flow (Uses Dev)

**Starting Point:** Create branch from `dev`

```
git checkout dev
git checkout -b feature/markytech/my-feature

Local Development
      │
      ▼
feature/markytech
   (from dev)
      │
      │ PR (even incomplete!)
      ▼
    DEV ──────► Dev Environment
      │         (test freely)
      │
      │ (when complete)
      │ PR + Review
      ▼
   STAGING ───► Stage Environment
      │
      │ PR + Review
      ▼
    PROD ─────► Production
```

**Key:** 
- ✅ Create feature branch from `dev`
- ✅ Markytech OWNS dev environment
- ✅ Can merge incomplete features to dev for testing
- 🔴 **CRITICAL:** Must keep dev branch updated with Adastra's work from staging

### 🔴 Mandatory Sync (Every 3-4 Days)

Since Adastra deploys to staging, Markytech MUST pull those changes into dev:

```bash
# Update dev branch with Adastra's changes
git checkout dev
git pull origin dev
git merge origin/staging
git push origin dev

# Then update your feature branch
git checkout feature/markytech/my-feature
git merge dev
```

**Why this is critical:**
- Adastra's code goes to staging (not dev)
- If dev branch falls behind, you'll have massive conflicts later
- You need Adastra's latest code to test integration
- Prevents deployment disasters

## Branch Relationships

```
PROD (production)
  ↑
  │ merges from
  │
STAGING (stage environment)
  ↑                    ↑
  │                    │
  │                    │ merges from
  │ merges from        │
  │                   DEV (dev environment)
  │                    ↑
  │                    │
  │                    │ merges from
  │                    │
feature/adastra    feature/markytech
(local testing)    (uses dev for testing)
```

## Sync Strategy

### 🔴 Team Markytech MUST Sync (Critical!)

Since Adastra bypasses dev and goes to staging, Markytech must actively pull those changes:

**Step 1: Sync dev branch with staging (Every 3-4 days)**
```
STAGING (has Adastra's new code)
      │
      │ git merge origin/staging
      ▼
    DEV (now has Adastra's code)
```

**Step 2: Sync your feature branch with dev**
```
    DEV (updated)
      │
      │ git merge dev
      ▼
feature/markytech (now integrated with Adastra's work)
```

**Complete commands:**
```bash
# 1. Update dev branch
git checkout dev
git pull origin dev
git merge origin/staging  # Get Adastra's changes
git push origin dev

# 2. Update your feature branch
git checkout feature/markytech/my-feature
git merge dev             # Get updated dev
git push origin feature/markytech/my-feature
```

**Schedule:** Every 3-4 days OR immediately after Adastra's staging deployment

**Why this prevents disasters:**
- ✅ Catches integration issues early
- ✅ Prevents massive merge conflicts
- ✅ Ensures your feature works with Adastra's latest code
- ✅ Smooth dev → staging merge when you're ready

## Timeline Comparison

### Adastra (2-3 days)
```
Day 1: Develop locally + local testing
Day 2: Merge to staging → test in Stage
Day 3: Merge to prod → Production
```

### Markytech (3-4 weeks)
```
Week 1-2: Develop + test in Dev (multiple times)
          Every 3-4 days: Sync dev with staging (get Adastra's updates)
Week 3:   Final dev testing → merge to staging
Week 4:   Stage testing → merge to prod
```

**Markytech Sync Schedule:**
- 🔴 Monday: Sync dev branch with staging
- 🔴 Thursday: Sync dev branch with staging
- 🔴 After any Adastra staging deployment: Sync immediately

## Key Benefits

✅ **For Markytech:**
- Own dev environment completely
- Deploy incomplete features anytime
- Test freely without pressure
- No impact on Adastra or production

✅ **For Adastra:**
- Faster deployment (skip dev)
- Less environments to manage
- Direct path: local → staging → prod

✅ **For Everyone:**
- Clear separation of concerns
- No environment conflicts
- Simple to understand
- Predictable workflows

## Critical Rules

1. **Markytech OWNS dev branch**
2. **Both teams use staging and prod**
3. 🔴 **Markytech MUST sync dev with staging every 3-4 days** (get Adastra's changes)
4. **Only complete features go to staging**
5. **Markytech syncs in 2 steps:** staging → dev → feature branch

---

Simple, clean, effective! 🎯
