# Contributing Guidelines

Thank you for considering contributing to this project! By participating in this project, you agree to follow these guidelines.

## How to Contribute

1. **Fork the repository**
   - Click the "Fork" button at the top right of the repository page.
2. **Clone your fork**
   ```bash
   git clone https://github.com/<your-username>/my-agent-demo.git
   cd my-agent-demo
   ```
3. **Create a new branch**
   ```bash
   git checkout -b <feature-or-bugfix-name>
   ```
4. **Make your changes**
   - Ensure your code follows the existing style and conventions.
   - Add tests for new functionality if applicable.
5. **Commit your changes**
   ```bash
   git add .
   git commit -m "Brief description of changes"
   ```
6. **Push to your fork**
   ```bash
   git push origin <feature-or-bugfix-name>
   ```
7. **Open a Pull Request**
   - Go to the original repository and click "New Pull Request".
   - Provide a clear title and description of your changes.

## Code Style

- Use **PEP 8** style for Python code (or appropriate style for the language used).
- Keep line lengths to a maximum of 80 characters where possible.
- Include docstrings for all public functions and classes.

## Testing

- Run existing tests before submitting a PR to ensure nothing is broken:
  ```bash
  pytest
  ```
- Add new tests for any new functionality.

## Documentation

- Update the `README.md` or other documentation files if your changes affect usage.
- Keep documentation clear, concise, and up‑to‑date.

## Issue Reporting

- Search existing issues before opening a new one.
- Provide a clear title, description, and steps to reproduce any bugs.

## Pull Request Review Process

- All PRs will be reviewed by maintainers.
- Be responsive to feedback and be prepared to make revisions.

## Code of Conduct

- This project follows the Contributor Covenant Code of Conduct. Please be respectful and inclusive.

---

By contributing, you agree that your contributions will be licensed under the same license as the project.
