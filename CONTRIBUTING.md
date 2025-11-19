# Contributing to Event Management Platform

Thank you for your interest in contributing! This document provides guidelines and instructions for contributing to the Event Management Platform.

## 📋 Code of Conduct

- Be respectful and inclusive
- Focus on constructive feedback
- Help maintain a positive community

## 🚀 Getting Started

### 1. Fork the Repository
```bash
git clone https://github.com/yourusername/event-management-platform.git
cd event-management-platform
```

### 2. Create a Feature Branch
```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/your-bug-fix
```

### 3. Install Dependencies
```bash
# Backend
cd backend
npm install

# Frontend
cd ../eventapp
npm install
```

## 📝 Commit Guidelines

Write clear, concise commit messages:

```bash
# Feature
git commit -m "feat: add user profile editing"

# Bug Fix
git commit -m "fix: correct booking status update logic"

# Documentation
git commit -m "docs: update API endpoint documentation"

# Refactor
git commit -m "refactor: simplify payment service"

# Tests
git commit -m "test: add validation tests for booking form"
```

### Commit Message Format
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Type**: feat, fix, docs, style, refactor, test, chore
**Scope**: Optional - specify area (e.g., booking, vendor, auth)
**Subject**: Use imperative mood, don't capitalize, no period

## 🧪 Testing

### Before Submitting PR:

1. **Run Frontend Tests**
   ```bash
   cd eventapp
   npm test
   ```

2. **Run Backend Tests**
   ```bash
   cd backend
   npm test
   ```

3. **Manual Testing**
   - Test your feature locally
   - Verify no console errors
   - Check responsive design
   - Test error scenarios

## 📋 Pull Request Process

### Before Creating PR:
1. ✅ Code follows project style
2. ✅ All tests pass
3. ✅ Documentation updated
4. ✅ No breaking changes (or documented)
5. ✅ Commit history is clean

### PR Template:
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Related Issues
Closes #issue-number

## How Has This Been Tested?
Describe testing procedure

## Screenshots (if applicable)
Add relevant screenshots

## Checklist
- [ ] Code follows style guidelines
- [ ] Tests pass locally
- [ ] Documentation updated
- [ ] No new warnings generated
```

## 💻 Code Style

### Frontend (React)
```javascript
// Use functional components with hooks
const MyComponent = () => {
  const [state, setState] = useState(initial);
  
  useEffect(() => {
    // effect logic
  }, [dependency]);
  
  return <div>{/* JSX */}</div>;
};

// Use meaningful variable names
const isValidEmail = email => email.includes('@');

// Use destructuring
const { name, email } = user;
```

### Backend (Node.js)
```javascript
// Use async/await
const getUser = async (userId) => {
  try {
    const user = await User.findById(userId);
    return user;
  } catch (error) {
    throw new Error('User not found');
  }
};

// Use meaningful route naming
app.post('/api/users', validateInput, createUser);

// Use middleware for cross-cutting concerns
app.use(authenticateToken);
```

### Database
```javascript
// Use meaningful collection names
const userSchema = new Schema({
  email: { type: String, required: true, unique: true },
  password: { type: String, required: true }
});

// Add indexes for frequently queried fields
userSchema.index({ email: 1 });
```

## 🔒 Security Considerations

When contributing, ensure:
- ✅ No credentials in code
- ✅ Input validation on all endpoints
- ✅ CORS properly configured
- ✅ Passwords hashed
- ✅ No sensitive data in logs
- ✅ SQL injection prevention

## 📚 Documentation

### Update These Files:
- README.md - if user-facing changes
- API docs - if endpoint changes
- CODE_STYLE.md - if adding new patterns
- DEPLOYMENT_GUIDE.md - if deployment changes

### Documentation Format:
```markdown
# Feature Title

## Description
Clear explanation of feature

## Usage
```bash
code example
```

## API
| Method | Endpoint | Description |
|--------|----------|-------------|

## Examples
```javascript
// code examples
```
```

## 🐛 Bug Reports

When reporting bugs, include:
- Step-by-step reproduction
- Expected behavior
- Actual behavior
- Screenshots/logs if applicable
- Environment (OS, browser, versions)

## 💡 Feature Requests

For feature suggestions:
- Clear description of problem
- Proposed solution
- Alternative approaches considered
- Use cases/examples

## 📦 Deployment

For Phase 2 features:
1. Create feature branch
2. Implement with tests
3. Create PR with documentation
4. After review and merge, create release tag
5. Deploy to staging environment
6. Test thoroughly
7. Deploy to production

## 🏆 Recognition

Contributors will be recognized in:
- Contributors section of README
- Release notes
- GitHub contributors page

## ❓ Questions?

- Check [FAQ](./FAQ.md)
- Review [Project Overview](./PROJECT_OVERVIEW.md)
- Open an issue for clarification

---

**Thank you for contributing!** 🙏
