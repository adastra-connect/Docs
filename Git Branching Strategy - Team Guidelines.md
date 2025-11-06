# Git Branching Strategy - Team Guidelines

## Overview
This document outlines our Git branching strategy for both **Frontend** and **Backend** repositories. We have two teams with different workflows:
- **Team Adastra**: Pushes changes frequently (daily/weekly)
- **Team Markytech**: Works on larger features (2-3 weeks)

This strategy ensures production stability while supporting both workflows.

---

## Branch Structure

### Permanent Branches

| Branch | Environment | Purpose | Protected |
|--------|-------------|---------|-----------|
| `prod` | Production | Production-ready code only | ✅ Yes |
| `staging` | Stage | Pre-production testing | ✅ Yes |
| `dev` | Development | Integration and testing | ✅ Yes |

### Temporary Branches

| Branch Type | Naming Convention | Example |
|-------------|-------------------|---------|
| Feature (Adastra) | `feature/adastra/description` | `feature/adastra/user-login` |
| Feature (Markytech) | `feature/markytech/description` | `feature/markytech/payment-gateway` |
| Hotfix | `hotfix/description` | `hotfix/critical-bug-fix` |
| Bugfix | `bugfix/description` | `bugfix/navbar-alignment` |

---

## Deployment Flow

```
Feature Branch → dev → staging → prod → Production
                 ↓       ↓        ↓
              Dev Env  Stage Env  Prod Env
```

**Rules:**
1. ✅ Always move code forward: dev → staging → prod
2. ❌ Never skip environments
3. ❌ Never merge directly to `prod`
4. ❌ Never merge directly to `staging` from feature branch

---

## Team Adastra Workflow (Frequent Deployments)

### Step-by-Step Process

#### 1. Create Feature Branch
```bash
# Make sure you're on latest dev
git checkout dev
git pull origin dev

# Create your feature branch
git checkout -b feature/adastra/user-profile-update
```

#### 2. Develop Your Feature
```bash
# Make your changes
git add .
git commit -m "Add user profile update functionality"

# Push to remote
git push origin feature/adastra/user-profile-update
```

#### 3. Merge to Dev
```bash
# Create Pull Request (PR) to dev branch
# Get 1 team member to review
# After approval, merge the PR

# Dev branch auto-deploys to Dev environment
```

#### 4. Test in Dev Environment
- Test your feature thoroughly
- Verify no breaking changes
- Check integration with other features

#### 5. Merge Dev to Staging
```bash
# Create PR: dev → staging
# Get approval from Team Lead
# Merge after approval

# Staging branch auto-deploys to Stage environment
```

#### 6. Test in Staging Environment
- Full QA testing
- Stakeholder review
- Smoke testing of all critical features

#### 7. Merge Staging to Prod (Production)
```bash
# Create PR: staging → prod
# Get approval from 2 reviewers (including Team Lead)
# Merge after approval

# Prod branch deploys to Production
```

#### 8. Cleanup
```bash
# Delete your feature branch after successful deployment
git branch -d feature/adastra/user-profile-update
git push origin --delete feature/adastra/user-profile-update
```

### Timeline Example
- **Day 1**: Create feature, complete development
- **Day 2**: Merge to dev, test in Dev environment
- **Day 3**: Merge to staging, test in Stage environment
- **Day 4**: Merge to prod, deploy to Production

---

## Team Markytech Workflow (Long-Running Features)

### Step-by-Step Process

#### 1. Create Feature Branch
```bash
# Make sure you're on latest dev
git checkout dev
git pull origin dev

# Create your feature branch
git checkout -b feature/markytech/payment-integration
```

#### 2. Develop Your Feature (Week 1-3)
```bash
# Make your changes daily
git add .
git commit -m "Add payment gateway API integration"
git push origin feature/markytech/payment-integration
```

#### 3. 🔴 CRITICAL: Sync with Dev Regularly (Every 2-3 Days)

**This is the most important step to prevent merge conflicts!**

```bash
# Fetch latest changes from remote
git fetch origin

# Make sure you're on your feature branch
git checkout feature/markytech/payment-integration

# Merge latest dev into your feature branch
git merge origin/dev

# If conflicts occur:
# 1. Resolve conflicts in your code editor
# 2. Test that everything still works
# 3. Commit the merge
git add .
git commit -m "Merge latest dev changes"
git push origin feature/markytech/payment-integration
```

**Sync Schedule:**
- ✅ Monday, Wednesday, Friday (recommended)
- ✅ Or every 2-3 days minimum
- ✅ Before any major code changes
- ✅ After Team Adastra's production deployments

#### 4. Final Merge Preparation (Week 3)

```bash
# One last sync before merging
git fetch origin
git checkout feature/markytech/payment-integration
git merge origin/dev

# Resolve any final conflicts
# Run all tests locally
# Ensure feature is 100% complete
```

#### 5. Merge to Dev
```bash
# Create Pull Request: feature/markytech/payment-integration → dev
# Request reviews from:
#   - Team Lead
#   - At least 1 developer from Team Adastra
#   - 1 developer from Team Markytech

# After approval, merge the PR
```

#### 6. Test in Dev Environment
- **Thorough testing required** (your feature was developed over weeks)
- Test all feature functionality
- Test integration with existing features
- Regression testing
- At least 2 days of testing in Dev

#### 7. Merge Dev to Staging
```bash
# Create PR: dev → staging
# Get approval from Team Lead
# Merge after approval
```

#### 8. Test in Staging Environment
- **Full QA cycle** (minimum 2-3 days)
- User acceptance testing (UAT)
- Performance testing
- Security testing (if applicable)
- Stakeholder sign-off required

#### 9. Coordinate Production Deployment
- **Announce deployment in team channel 2 days in advance**
- Coordinate with Team Adastra to avoid conflicts
- Choose low-traffic time for deployment
- Prepare rollback plan

#### 10. Merge Staging to Prod (Production)
```bash
# Create PR: staging → prod
# Get approval from:
#   - Team Lead (both teams)
#   - 2 senior developers

# After approval, merge
# Monitor production closely for 1-2 hours after deployment
```

#### 11. Cleanup
```bash
# Delete your feature branch
git branch -d feature/markytech/payment-integration
git push origin --delete feature/markytech/payment-integration
```

### Timeline Example
- **Week 1**: 
  - Day 1: Create feature branch, start development
  - Day 3: First sync with dev
  - Day 5: Second sync with dev
- **Week 2**:
  - Day 2: Sync with dev
  - Day 4: Sync with dev
- **Week 3**:
  - Day 1: Final sync with dev
  - Day 2: Merge to dev, test in Dev environment
  - Day 3-4: Test in Dev environment
  - Day 5: Merge to staging
- **Week 4**:
  - Day 1-2: Test in Stage environment
  - Day 3: Coordinate with Team Adastra
  - Day 4: Deploy to Production

---

## Handling Hotfixes (Emergency Production Fixes)

### When to Use Hotfix
- Critical production bug
- Security vulnerability
- Data integrity issue
- Service is down

### Hotfix Process

```bash
# 1. Create hotfix branch from prod
git checkout prod
git pull origin prod
git checkout -b hotfix/critical-login-bug

# 2. Fix the issue
# Make minimal changes - only fix the critical issue
git add .
git commit -m "Fix critical login bug"
git push origin hotfix/critical-login-bug

# 3. Create PR to prod
# Get expedited review (1 reviewer for emergencies)
# Merge to prod

# 4. Deploy to production immediately

# 5. IMPORTANT: Backport to other branches
# Create PR: hotfix/critical-login-bug → staging
# Create PR: hotfix/critical-login-bug → dev

# 6. Merge to staging and dev to keep branches in sync

# 7. Delete hotfix branch
git branch -d hotfix/critical-login-bug
git push origin --delete hotfix/critical-login-bug
```

---

## Branch Protection Rules

### Prod Branch (Production)
- ✅ Require pull request reviews (2 approvers)
- ✅ Require status checks to pass (CI/CD tests)
- ✅ Require conversation resolution before merging
- ❌ No direct commits allowed
- ❌ No force push allowed
- ✅ Require branches to be up to date before merging

### Staging Branch
- ✅ Require pull request reviews (1 approver - Team Lead)
- ✅ Require status checks to pass
- ✅ Require conversation resolution before merging
- ❌ No direct commits allowed
- ❌ No force push allowed

### Dev Branch
- ✅ Require pull request reviews (1 approver)
- ✅ Require status checks to pass
- ✅ Require conversation resolution before merging
- ❌ No direct commits allowed

---

## Pull Request Guidelines

### PR Title Format
```
[Team Name] - Brief description

Examples:
[Adastra] - Add user profile update feature
[Markytech] - Implement payment gateway integration
[Hotfix] - Fix critical login authentication bug
```

### PR Description Template
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing Done
- [ ] Tested locally
- [ ] Tested in Dev environment
- [ ] Tested in Stage environment
- [ ] Unit tests added/updated
- [ ] Integration tests passed

## Team
- [ ] Adastra
- [ ] Markytech

## Affected Repositories
- [ ] Frontend
- [ ] Backend
- [ ] Both

## Screenshots/Videos (if applicable)
Add here

## Related Issues/Tickets
Link to Jira/ticket

## Checklist
- [ ] Code follows project coding standards
- [ ] Self-reviewed the code
- [ ] Commented complex code sections
- [ ] Updated documentation
- [ ] No console.log or debug code left
- [ ] Environment variables documented (if added)

## Deployment Notes
Any special instructions for deployment?

## Rollback Plan
How to rollback if issues occur?
```

---

## Resolving Merge Conflicts

### Prevention
1. **Sync regularly** (Team Markytech: every 2-3 days)
2. **Communicate** with other team about working areas
3. **Keep PRs small** when possible
4. **Review changes** before merging

### When Conflicts Occur

```bash
# 1. Fetch latest changes
git fetch origin

# 2. Try to merge
git merge origin/dev

# 3. If conflicts appear, Git will show:
# CONFLICT (content): Merge conflict in file.js

# 4. Open conflicted files, look for:
<<<<<<< HEAD
Your changes
=======
Changes from dev
>>>>>>> origin/dev

# 5. Resolve conflicts:
# - Keep your changes
# - Keep their changes
# - Combine both changes
# - Rewrite completely

# 6. Remove conflict markers (<<<<, ====, >>>>)

# 7. Test your code thoroughly!

# 8. Complete the merge
git add .
git commit -m "Resolve merge conflicts with dev"
git push origin your-branch-name
```

### Need Help with Conflicts?
1. Don't panic
2. Ask team member for help
3. Use VS Code's merge conflict resolver
4. Test thoroughly after resolving

---

## Communication Protocol

### Daily
- **Team Adastra**: Announce planned deployments in team channel
- **Team Markytech**: Share progress updates on long-running features

### Every 2-3 Days
- **Team Markytech**: Confirm sync with dev branch completed

### Weekly (Team Sync Meeting)
- Review upcoming features
- Coordinate deployment schedule
- Discuss any blocking issues
- Review merge conflicts or difficulties

### Before Large Merges
- **Team Markytech**: Announce merge plan 2 days before
- **Team Adastra**: Confirm no conflicting deployments planned
- **Both teams**: Coordinate testing resources

---

## Frontend + Backend Coordination

### When Feature Spans Both Repositories

1. **Use matching branch names**
   ```
   Frontend: feature/markytech/payment-integration
   Backend:  feature/markytech/payment-integration
   ```

2. **Document dependencies in PR**
   ```
   Depends on: [Backend PR #123](link)
   Related: [Frontend PR #456](link)
   ```

3. **Merge in correct order**
   - Usually: Backend first, then Frontend
   - Or: Merge both to dev at same time
   - Coordinate with team

4. **Test together**
   - Ensure both repos are at correct branch in each environment
   - Test integration thoroughly

---

## Cheat Sheet - Quick Commands

### For Team Adastra (Quick Feature)
```bash
# Start
git checkout dev && git pull origin dev
git checkout -b feature/adastra/my-feature

# Work and commit
git add . && git commit -m "message"
git push origin feature/adastra/my-feature

# Create PR to dev → test → PR to staging → test → PR to prod
```

### For Team Markytech (Long Feature)
```bash
# Start
git checkout dev && git pull origin dev
git checkout -b feature/markytech/my-feature

# Every 2-3 days (CRITICAL!)
git fetch origin
git merge origin/dev
# Resolve conflicts if any
git push origin feature/markytech/my-feature

# When done
# Create PR to dev → extensive testing → PR to staging → extensive testing → PR to prod
```

### Check Branch Status
```bash
# See current branch
git branch

# See all branches
git branch -a

# See commits ahead/behind
git status
```

---

## Troubleshooting

### "My branch is behind dev"
```bash
git fetch origin
git merge origin/dev
```

### "I committed to wrong branch"
```bash
# Move last commit to correct branch
git log  # Copy commit hash
git checkout correct-branch
git cherry-pick <commit-hash>
git checkout wrong-branch
git reset --hard HEAD~1
```

### "I need to undo last commit"
```bash
# Keep changes
git reset --soft HEAD~1

# Discard changes
git reset --hard HEAD~1
```

### "Production is broken, need to rollback"
```bash
# Find last working commit
git log

# Create hotfix with previous version
git checkout prod
git checkout -b hotfix/rollback-to-previous
git revert <bad-commit-hash>
git push origin hotfix/rollback-to-previous

# Create PR to prod, get expedited approval, merge
```

---

## Best Practices

### ✅ DO
- Sync feature branches regularly with dev (Team Markytech)
- Write clear commit messages
- Test thoroughly in each environment
- Keep PRs focused on single feature
- Request reviews promptly
- Communicate deployment plans
- Delete branches after merging
- Tag releases in production

### ❌ DON'T
- Skip environments (dev → staging → prod)
- Merge without testing
- Force push to protected branches
- Commit secrets or credentials
- Leave commented-out code
- Ignore merge conflicts
- Deploy on Fridays without urgent need
- Merge your own PRs without review

---

## Getting Help

### Questions About:
- **Branching strategy**: Contact Team Lead
- **Merge conflicts**: Ask in dev channel or Team Lead
- **CI/CD failures**: Check with DevOps
- **Code review**: Tag reviewers in PR
- **Deployment issues**: Contact Team Lead immediately



---

## Version History
- **v1.0** - Initial strategy document (November 2025)

---

**Remember**: The goal is to keep production stable while allowing both teams to work efficiently. When in doubt, communicate with your team!
