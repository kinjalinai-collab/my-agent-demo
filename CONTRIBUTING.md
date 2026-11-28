# Contributing Guidelines

Thank you for considering contributing to this project! By participating, you agree to abide by the following guidelines to help maintain a healthy, collaborative, and inclusive environment.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How to Contribute](#how-to-contribute)
  - [Reporting Bugs](#reporting-bugs)
  - [Suggesting Enhancements](#suggesting-enhancements)
  - [Submitting Pull Requests](#submitting-pull-requests)
- [Development Setup](#development-setup)
- [Commit Message Guidelines](#commit-message-guidelines)
- [License](#license)

## Code of Conduct

Please read and follow our [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) (if present) or adhere to the general open‑source community standards: be respectful, inclusive, and constructive.

## How to Contribute

### Reporting Bugs

1. Search the existing issues to see if the bug has already been reported.
2. If not, open a new issue with:
   - A clear title.
   - Steps to reproduce the bug.
   - Expected vs. actual behavior.
   - Any relevant environment details (OS, Python version, etc.).

### Suggesting Enhancements

1. Check the issue tracker for similar ideas.
2. Open a new issue describing the proposed feature, its motivation, and any design considerations.

### Submitting Pull Requests

1. Fork the repository and create a new branch for your work (`git checkout -b my-feature`).
2. Ensure your changes are well‑tested and pass existing tests.
3. Follow the commit message guidelines below.
4. Push your branch and open a pull request targeting the `main` branch.
5. Fill out the PR template (if present) and provide a clear description of what the PR does.

## Development Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/your-repo.git
   cd your-repo
   ```
2. (Optional) Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run the test suite to ensure everything is working:
   ```bash
   pytest
   ```

## Commit Message Guidelines

- Use the **imperative** mood (e.g., "Add feature X" not "Added feature X").
- Keep the subject line under 50 characters.
- Separate the subject from the body with a blank line.
- Explain **what** and **why** in the body, not just **how**.
- Reference related issues using `closes #<issue_number>`.

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (see `LICENSE`).

---

Happy coding!