# Contributing to CellRoute

Thank you for your interest in contributing to CellRoute! This document provides guidelines for contributing to the project.

## 🚀 Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally
   ```bash
   git clone https://github.com/YOUR_USERNAME/cellroute.git
   cd cellroute
   ```
3. **Create a branch** for your feature
   ```bash
   git checkout -b feature/your-feature-name
   ```

## 📝 Code Style

### Python
- Follow [PEP 8](https://pep8.org/) style guide
- Use meaningful variable and function names
- Add docstrings to functions and classes
- Maximum line length: 100 characters

Example:
```python
def calculate_signal_score(segments: list) -> float:
    """
    Calculate average signal quality score from route segments.
    
    Args:
        segments: List of route segments with signal data
        
    Returns:
        float: Normalized signal score between 0 and 1
    """
    percentages = [(seg['signal'] + 120) / 60 for seg in segments]
    return sum(percentages) / len(percentages)
```

### JavaScript
- Use `const` and `let`, avoid `var`
- Use meaningful variable names
- Add comments for complex logic
- Use semicolons consistently

## 🧪 Testing

Before submitting:
1. Test your changes locally
2. Ensure all modules start without errors
3. Test end-to-end route calculation
4. Check browser console for errors

## 📦 Commit Guidelines

Use clear, descriptive commit messages:

```bash
# Good commits
git commit -m "Add drop zone detection for tunnels"
git commit -m "Fix: Correct grid cell boundary calculation"
git commit -m "Improve: Optimize KD-Tree queries by 30%"

# Bad commits
git commit -m "fix bug"
git commit -m "updates"
git commit -m "stuff"
```

Format:
- **Add**: New feature
- **Fix**: Bug fix
- **Improve**: Performance or code quality improvement
- **Update**: Dependency or documentation update
- **Refactor**: Code restructuring without functionality change

## 🔄 Pull Request Process

1. **Update documentation** if you've changed functionality
2. **Test thoroughly** - both modules and frontend
3. **Describe your changes** clearly in the PR description
4. **Link related issues** (e.g., "Fixes #123")

### PR Template
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Performance improvement
- [ ] Documentation update

## Testing
How you tested your changes

## Screenshots
If applicable, add screenshots
```

## 🐛 Reporting Bugs

Use GitHub Issues with:
- **Clear title**: "Module 2: Grid calculation error for coordinates outside bounds"
- **Steps to reproduce**: Detailed steps
- **Expected behavior**: What should happen
- **Actual behavior**: What actually happens
- **Environment**: OS, Python version, browser

## 💡 Suggesting Features

Create a GitHub Issue with:
- **Use case**: Why is this needed?
- **Proposed solution**: How would it work?
- **Alternatives**: Other options considered

## 📂 Project Structure

Understanding the codebase:

```
cellroute/
├── frontend/
│   └── cellroute_heatmap.html    # All frontend code (HTML/CSS/JS)
├── backend/
│   ├── module1-routing/
│   │   └── main.py               # Routing orchestration
│   └── module2-connectivity/
│       ├── server.py             # API endpoints
│       ├── connectivity_grid.py  # Grid computation
│       └── signal_ai.py          # ML predictor
```

## 🎯 Areas for Contribution

We especially welcome contributions in:

### Easy (Good First Issues)
- Documentation improvements
- Additional city data (OpenCellID exports)
- UI/UX enhancements
- Test coverage

### Medium
- Performance optimizations
- Additional routing parameters
- Better error handling
- Mobile responsiveness

### Advanced
- Multi-carrier support
- Real-time traffic integration
- Crowdsourced data collection
- Mobile app (React Native)

## 📞 Questions?

- **General questions**: GitHub Discussions
- **Bug reports**: GitHub Issues
- **Security issues**: Email cellroute@example.com (do not create public issue)

## 🙏 Thank You!

Your contributions make CellRoute better for everyone. We appreciate your time and effort!

---

**Happy Coding! 🚀**
