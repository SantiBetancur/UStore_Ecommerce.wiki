
### **Branch Naming Convention:**
- **Feature branches:** `feature/short-description` (e.g., `feature/seller-verification`)
- **Bug fixes:** `bugfix/issue-description` (e.g., `bugfix/cart-total-calculation`)
- **Hotfixes:** `hotfix/critical-issue` (e.g., `hotfix/payment-security-patch`)
- **Release branches:** `release/version-number` (e.g., `release/v1.2.0`)

### **Commit Message Standards:**
Follow the **Conventional Commits** specification:

#### **Format:**
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

#### **Types:**
- **feat:** New feature for the university marketplace
- **fix:** Bug fix
- **docs:** Documentation changes
- **style:** Code style changes (formatting, no logic changes)
- **refactor:** Code refactoring
- **test:** Adding or modifying tests
- **chore:** Maintenance tasks

#### **Examples:**
```bash
feat(seller): add university email verification system
fix(cart): resolve price calculation error for bulk orders
docs(api): update seller registration endpoint documentation
refactor(models): optimize product search query performance
test(payments): add integration tests for payment processing
chore(deps): update Django to version 4.2.7
```

### **Branch Protection Rules:**
1. **Main branch (`main`):** 
   - Requires pull request reviews (Architect Review)
   - Status checks must pass
   - No direct pushes allowed
   
2. **Develop branch (`develop`):** 
   - Requires pull request
   - Allows administrator force pushes
   - Status checks must pass
   
3. **Feature branches:** 
   - No restrictions
   - Regular pushes allowed
   - Must be up to date with develop before merging
   
4. **Release branches:** 
   - Requires pull request reviews
   - Only hotfixes allowed after creation

### **Workflow Process:**
1. **Feature Development:**
   - Create feature branch from `develop`
   - Follow coding standards and write tests
   - Create pull request to `develop`
   - Code review and approval required
   - Merge to `develop` after approval

2. **Release Process:**
   - Create release branch from `develop`
   - Final testing and bug fixes on release branch
   - Merge release branch to `main` and tag version
   - Deploy to production
   - Merge `main` back to `develop`

3. **Hotfix Process:**
   - Create hotfix branch from `main`
   - Apply critical fixes
   - Test thoroughly
   - Merge to both `main` and `develop`
   - Deploy immediately

---

