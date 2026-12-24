# Contributing to ParallelAsync

Thank you for your interest in contributing to ParallelAsync! This document provides guidelines and information to help you contribute effectively.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Environment](#development-environment)
- [How to Contribute](#how-to-contribute)
- [Pull Request Process](#pull-request-process)
- [Coding Standards](#coding-standards)
- [Static Analysis and Security Policy](#static-analysis-and-security-policy)
- [Testing Requirements](#testing-requirements)
- [Communication](#communication)
- [License](#license)

## Code of Conduct

We are committed to providing a welcoming and inclusive environment for all contributors. Please be respectful and professional in all interactions.

## Getting Started

1. Fork the repository on GitHub
2. Clone your fork locally
3. Set up your development environment (see below)
4. Create a new branch for your changes
5. Make your changes and commit them
6. Push to your fork and submit a pull request

## Development Environment

### Prerequisites

- **.NET 10 SDK** - Required for building the project
- **Visual Studio 2026** (recommended) - Provides the best development experience
- **Visual Studio Code** with C# extensions (alternative) - Also supported for development

### Setup

```bash
# Clone your fork
git clone https://github.com/YOUR-USERNAME/ParallelAsync.git
cd ParallelAsync

# Restore dependencies
dotnet restore

# Build the solution
dotnet build

# Run tests
dotnet test
```

## How to Contribute

### Reporting Bugs

- Use the GitHub [issue templates](.github/ISSUE_TEMPLATE.md) provided
- Include a clear description of the issue
- Provide steps to reproduce the problem
- Include any relevant error messages or logs

### Suggesting Enhancements

- Use the GitHub [issue templates](.github/ISSUE_TEMPLATE.md) provided
- Clearly describe the enhancement and its benefits
- Explain why this enhancement would be useful to most users

### Submitting Changes

**For significant work:**
- Always create an issue first to discuss the proposed changes
- Reference the issue number in your commits and pull request

**For minor changes (typos, dependency bumps, etc.):**
- You may submit a pull request directly with a clear description

## Pull Request Process

1. **Target Branch**: Always target the `master` branch with your pull requests

2. **Before Submitting**:
   - Ensure all tests pass locally
   - Add tests for new features or bug fixes
   - Add benchmarks when applicable (for performance-related changes)
   - Follow the project's coding standards (see below)
   - Update documentation if needed

3. **PR Description**:
   - Provide a clear description of the changes
   - Reference related issues using `#issue-number`
   - Explain the reasoning behind the changes
   - Describe any breaking changes

4. **Review Process**:
   - Address any feedback from maintainers
   - Keep your branch up to date with master if needed
   - Be patient - reviews may take some time

5. **Merge Strategy**: This project uses merge commits to maintain a clear history

## Coding Standards

### C# Conventions

- Follow a slightly updated flavor of the **Microsoft C# Coding Conventions**
- The project includes an `.editorconfig` file that helps enforce these standards
- Ensure your IDE respects the `.editorconfig` settings
- In case you feel you have a valid reason to deviate, please justify in the related PR/comments

### General Guidelines

- Write clear, self-documenting code
- Use meaningful variable and method names
- Add XML documentation comments for public APIs
- Keep methods focused and concise
- Avoid unnecessary complexity

## Static Analysis and Security Policy

The `CSRakowski.Parallel` library project references two analyzer packages: `Microsoft.CodeAnalysis.NetAnalyzers` and `SecurityCodeScan.VS2019`. Severities for their rules are set in `.editorconfig`. The `analyze` job in the GitHub Actions workflow runs the analyzers and the package vulnerability scan, and uploads its results as the `static-analysis-results` artifact (`analyzer-results.log` and `vulnerability-report.txt`).

### Warning Policy

- Analyzer warnings show up in your local `dotnet build` output. They do not stop a local build.
- The `analyze` job builds with `TreatWarningsAsErrors=true`, so any warning fails that job.
- Fix a warning in the code you change. If the warning does not apply, suppress it with a justification (see [Suppressing a Finding](#suppressing-a-finding)).
- To reproduce the CI analysis locally, run `dotnet build --no-restore --configuration Release -p:EnforceCodeStyleInBuild=true -p:TreatWarningsAsErrors=true`.

### Enforcement

The `analyze` job is in Phase 1 of the rollout and sets `continue-on-error: true`. Findings appear in the job log and the `static-analysis-results` artifact, but a failing `analyze` job does not block pull requests. After the Phase 1 results have been reviewed, `continue-on-error` is removed and the job becomes mandatory. Update this section when that change is made.

Security findings are handled as follows:

- **SecurityCodeScan (SCS) findings are errors.** The analyze job passes `TreatWarningsAsErrors=true` and `--warnaserror`, so every SCS finding fails the job, the same as any other analyzer warning.
- **Vulnerable packages fail the job.** The job runs `dotnet list package --vulnerable --include-transitive`. A vulnerable direct or transitive package fails the job.
- **Deprecated packages are informational.** The job runs `dotnet list package --deprecated --include-transitive` and records the result in `vulnerability-report.txt`. Deprecated packages do not fail the job.

### Suppressing a Finding

Suppress a finding only when the rule does not apply to the code, or when the flagged code is intentional and safe. Follow these rules:

- **Use the specific rule ID.** Blanket suppressions, such as disabling a whole category, are not accepted.
- **Add a justification comment.** Explain why the code is safe in the same comment as the suppression.
- **Keep the scope small.** Suppress the narrowest scope that works.
- **Explain the suppression in the PR description.** Reviewers need to see each suppression and its reason.

There are two ways to suppress a finding.

**Inline `#pragma`** for a single statement or block:

```csharp
#pragma warning disable SCS0005 // Justification: jitter for retry backoff, not used for security
var jitter = new Random();
#pragma warning restore SCS0005
```

**Scoped `.editorconfig` override** for a specific file. Add a section that matches only that file:

```ini
[src/CSRakowski.Parallel/Helpers/ListHelpers.cs]
# Justification: <why this rule does not apply to this file>
dotnet_diagnostic.CA1062.severity = none
```

Changes to the global severities in `.editorconfig` affect every file. Call them out explicitly in the PR description and expect maintainer review.

## Testing Requirements

### Required for All Contributions

- **All existing tests must pass** - No exceptions
- **New features must include tests** - Demonstrate functionality and prevent regressions
- **Bug fixes should include tests** - Prevent the issue from reoccurring
- **Benchmarks when applicable** - Add benchmarks for performance-sensitive features

### Running Tests

```bash
# Run all tests
dotnet test

# Run tests with verbose output
dotnet test --logger "console;verbosity=detailed"
```

### Running Benchmarks

```bash
# Navigate to the benchmark project and run
dotnet run -c Release --project tests/CSRakowski.Parallel.Benchmarks
```

## Communication

- **Questions and Discussions**: Use GitHub Issues
- **Bug Reports**: Use GitHub Issues with the appropriate template
- **Feature Requests**: Use GitHub Issues with the appropriate template

Please keep all project-related communication in GitHub Issues to maintain transparency and allow others to benefit from the discussion.

## License

By submitting code to this project, you acknowledge that your contributions will be licensed under the same license as the project (see [LICENSE](LICENSE) file). You confirm that you have the right to submit the code and agree to the project's license terms.

---

Thank you for contributing to ParallelAsync! Your efforts help make this library better for everyone.
