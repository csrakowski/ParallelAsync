# Requirements Document

## Introduction

This document specifies requirements for adding static code analysis and vulnerability scanning to the CSRakowski.ParallelAsync .NET library's GitHub Actions CI pipeline. The implementation uses a self-contained approach with NuGet-based analyzers to improve code quality and satisfy OpenSSF Best Practices badge requirements.

## Glossary

- **CI_Pipeline**: The GitHub Actions workflow that builds, tests, and analyzes the project
- **Static_Analyzer**: A tool that examines source code for potential issues without executing it
- **Vulnerability_Scanner**: A tool that identifies security vulnerabilities in code and dependencies
- **NetAnalyzers**: Microsoft's official .NET code quality and style analyzers
- **Security_Code_Scan**: Security-focused static analyzer for .NET projects
- **OpenSSF_Badge**: Open Source Security Foundation Best Practices badge certification

## Requirements

### Requirement 1: Microsoft .NET Analyzers Integration

**User Story:** As a maintainer, I want Microsoft's official analyzers integrated into the project, so that code quality issues are detected during builds.

#### Acceptance Criteria

1. THE Project SHALL reference Microsoft.CodeAnalysis.NetAnalyzers package for code quality analysis
2. WHEN the project is built, THE NetAnalyzers SHALL execute and report code quality warnings
3. THE Project SHALL configure analyzer severity levels via an .editorconfig or ruleset file
4. THE NetAnalyzers SHALL support all target frameworks (net10.0, net8.0, net472, netstandard2.0)

### Requirement 2: Security Code Scan Integration

**User Story:** As a security-conscious maintainer, I want Security Code Scan integrated, so that security vulnerabilities are detected early.

#### Acceptance Criteria

1. THE Project SHALL reference SecurityCodeScan.VS2019 package for security-focused analysis
2. WHEN the project is built, THE SecurityCodeScan SHALL identify potential security vulnerabilities
3. THE SecurityCodeScan SHALL report findings as build warnings or errors
4. THE SecurityCodeScan SHALL support all target frameworks in the project

### Requirement 3: Dependency Vulnerability Scanning

**User Story:** As a maintainer, I want dependency vulnerability scanning, so that known vulnerabilities in NuGet packages are detected.

#### Acceptance Criteria

1. THE CI_Pipeline SHALL run `dotnet list package --vulnerable` during build process
2. WHEN vulnerable packages are detected, THE CI_Pipeline SHALL fail and report the vulnerabilities
3. THE CI_Pipeline SHALL run `dotnet list package --deprecated` to detect deprecated packages
4. THE Dependabot configuration SHALL enable security updates for vulnerable dependencies

### Requirement 4: Analysis Report Artifacts

**User Story:** As a maintainer, I want analysis results preserved as artifacts, so that I can review historical analysis results.

#### Acceptance Criteria

1. WHEN the CI_Pipeline runs, THE CI_Pipeline SHALL upload analysis results as GitHub Actions artifacts
2. THE CI_Pipeline SHALL upload analyzer output logs for troubleshooting
3. THE CI_Pipeline SHALL preserve build warnings and errors in the build log
4. THE CI_Pipeline SHALL retain artifacts for the GitHub Actions retention period

### Requirement 5: Build Warnings as Errors Policy

**User Story:** As a maintainer, I want critical analyzer warnings treated as errors, so that code quality issues are enforced.

#### Acceptance Criteria

1. WHERE security analyzer warnings are detected, THE CI_Pipeline SHALL fail the build
2. THE Project configuration SHALL define which analyzer rules cause build failures
3. THE CI_Pipeline SHALL allow informational warnings without failing the build
4. THE Project documentation SHALL explain the warning policy for contributors

### Requirement 6: OpenSSF Best Practices Badge Compliance

**User Story:** As a maintainer, I want the project to satisfy OpenSSF badge requirements, so that the project demonstrates security best practices.

#### Acceptance Criteria

1. WHEN static analysis is implemented, THE Project SHALL satisfy the OpenSSF static analysis requirement
2. THE Project SHALL enable at least one static analysis tool for the primary language (C#)
3. THE Project SHALL address static analysis findings within a defined time period
4. THE Project documentation SHALL reference the static analysis tools used

### Requirement 7: Non-Breaking Integration

**User Story:** As a maintainer, I want static analysis integration to not break existing builds, so that the project remains buildable for contributors.

#### Acceptance Criteria

1. WHEN static analysis tools are added, THE Project SHALL continue to build successfully
2. THE Analyzer configurations SHALL not introduce breaking changes to existing code
3. THE CI_Pipeline SHALL continue to run existing build and test steps
4. THE New analysis steps SHALL be optional or non-blocking during initial rollout phase
5. WHERE existing code has warnings, THE Project configuration SHALL allow temporary suppression during transition

## Notes

### Tool Selection Rationale

- **Microsoft.CodeAnalysis.NetAnalyzers**: Official Microsoft analyzers, included by default in .NET SDK 5.0+, highly recommended for all .NET projects
- **SecurityCodeScan**: Specifically designed for .NET security analysis, free and self-contained
- **CodeQL**: Rejected at this time due to desire to focus on self-contained solutions
- **SonarCloud**: Rejected at this time due to desire to focus on self-contained solutions
- **Roslynator**: Investigated but rejected for now - Microsoft NetAnalyzers will serve the project's needs

### Implementation Order

1. Add NuGet analyzer packages (NetAnalyzers, SecurityCodeScan) - immediate local feedback
2. Add vulnerability scanning commands to CI
3. Configure warning policies
