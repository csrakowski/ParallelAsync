# Implementation Plan: Static Analysis CI Pipeline

## Overview

This implementation plan adds self-contained static analysis and vulnerability scanning to the CSRakowski.ParallelAsync .NET library's CI pipeline. The approach uses NuGet-based analyzers (Microsoft.CodeAnalysis.NetAnalyzers, SecurityCodeScan) and built-in .NET CLI vulnerability scanning, with a phased rollout strategy to avoid breaking existing builds.

**Important:** All tasks in this plan are designed to be validated **locally** without pushing to GitHub. The final task (Task 10) provides an "Online Setup Checklist" for the user to follow when ready to enable CI.

## Tasks

- [x] 1. Add analyzer package references to project file
  - Add `Microsoft.CodeAnalysis.NetAnalyzers` package reference (version 9.0.0)
  - Add `SecurityCodeScan.VS2019` package reference (version 5.0.0)
  - Configure `PrivateAssets="all"` and `IncludeAssets` to prevent runtime dependency
  - _Requirements: 1.1, 2.1_

  **Local Validation:**
  - Run `dotnet restore` to fetch new packages
  - Run `dotnet build` to verify project compiles with new analyzer references
  - Confirm no new errors from missing packages

- [x] 2. Configure analyzer severity in .editorconfig
  - [x] 2.1 Add NetAnalyzers category severity configuration
    - Set Security category to error, Performance/Reliability/Usage to warning, Design/Documentation to suggestion
    - _Requirements: 1.3, 5.2_

  - [x] 2.2 Add specific rule overrides for library patterns
    - Set CA1031 (exception catching) to suggestion
    - Set CA1062 (argument validation) to suggestion
    - Set CA1716 (keyword matching) to none
    - Set CA2007 (ConfigureAwait) to suggestion
    - _Requirements: 7.2_

  - [x] 2.3 Add SecurityCodeScan severity configuration
    - Set all SCS rules to warning for initial phase
    - _Requirements: 2.3, 5.1_

  **Local Validation:**
  - Run `dotnet build` to see analyzer warnings/errors in build output
  - Confirm .editorconfig changes affect reported warnings
  - Verify severity settings match intended enforcement levels

- [x] 3. Add static analysis job to GitHub Actions workflow
  - [x] 3.1 Create analyze job definition
    - Add job with `needs: build` dependency
    - Configure .NET setup for 8.0.x and 10.0.x
    - Add restore dependencies step
    - _Requirements: 3.1_

  - [x] 3.2 Implement static analysis execution step
    - Run `dotnet build` with `--no-restore`
    - Enable `EnforceCodeStyleInBuild` and `TreatWarningsAsErrors`
    - Add `/warnaserror:SCS` for security findings
    - Capture output to `analyzer-results.log`
    - _Requirements: 1.2, 2.2, 5.1_

  - [x] 3.3 Add vulnerability scanning step
    - Run `dotnet list package --vulnerable`
    - Run `dotnet list package --deprecated`
    - Capture output to `vulnerability-report.txt`
    - Set environment variable for vulnerability detection
    - _Requirements: 3.1, 3.2, 3.3_

  **Local Validation:**
  - Validate YAML syntax: `cat .github/workflows/dotnetcore.yml | head -100` (no syntax errors)
  - Run vulnerability scan locally: `dotnet list package --vulnerable --include-transitive`
  - Run deprecation check locally: `dotnet list package --deprecated`
  - Save outputs to local files for inspection before CI upload
  - **Note:** This task creates CI configuration but does NOT push to GitHub yet

- [x] 4. Add artifact upload for analysis results
  - [x] 4.1 Configure artifact upload step
    - Upload `analyzer-results.log` and `vulnerability-report.txt`
    - Use `if: always()` to upload on failure
    - Set 30-day retention period
    - _Requirements: 4.1, 4.2, 4.4_

  - [x] 4.2 Add failure condition step
    - Fail job when `ANALYSIS_EXIT_CODE != 0` or `VULNERABILITIES_FOUND == true`
    - Output error message directing to artifacts
    - _Requirements: 3.2, 5.1_

- [x] 5. Checkpoint - Verify local analysis runs successfully
  - Run `dotnet build` and verify analyzer output appears
  - Run `dotnet list package --vulnerable` and verify no critical findings
  - Run `dotnet list package --deprecated` and verify deprecation status
  - Verify YAML file syntax is valid (no parse errors)
  - Ensure existing build workflow file structure unchanged

- [x] 6. Update documentation
  - [x] 6.1 Update README.md
    - Add static analysis section describing tools used
    - Document NuGet analyzer packages
    - Reference OpenSSF compliance
    - _Requirements: 6.4_

  - [x] 6.2 Update CONTRIBUTING.md
    - Document warning policy for contributors
    - Explain security findings enforcement
    - Describe suppression mechanism for justified cases
    - _Requirements: 5.4, 7.5_

- [x] 7. Checkpoint - Verify documentation is complete
  - Ensure README has static analysis section
  - Ensure CONTRIBUTING has warning policy
  - Ensure OpenSSF badge requirements are documented

- [x] 8. Implement Phase 1 non-breaking rollout configuration
  - [x] 8.1 Add `continue-on-error: true` to analysis job in YAML
    - Ensure analysis runs but doesn't block PRs initially
    - _Requirements: 7.4_

  - [x] 8.2 Verify local build succeeds with all changes
    - Run `dotnet build` to confirm project still compiles
    - Run `dotnet test` to confirm tests pass
    - Run `dotnet pack` to confirm package creation works
    - _Requirements: 7.1, 7.3_

  **Note:** This task configures CI for phased rollout but does NOT push to GitHub. The `continue-on-error: true` setting will take effect when the changes are pushed.

- [x] 9. Final checkpoint - Verify all local requirements are satisfied
  - All analyzer packages referenced correctly and restore successfully
  - EditorConfig configured with appropriate severities
  - CI workflow YAML has valid syntax and includes analysis job
  - Documentation updated locally
  - Local `dotnet build` succeeds
  - Local `dotnet test` passes
  - Local vulnerability scan shows no critical issues
  - OpenSSF badge requirements are documented

- [ ] 10. Online Setup Checklist (execute when ready to enable CI)
  - This task lists **manual online steps** to perform after all local validation is complete.
  - **Do NOT push to GitHub until local validation (tasks 1-9) is verified.**

  **Online Steps:**
  1. **Push changes to GitHub:**
     - Commit all local changes (project file, .editorconfig, workflow YAML, documentation)
     - Push to the repository (create a feature branch or push to mainline)

  2. **Verify GitHub Actions is enabled:**
     - Navigate to repository Settings → Actions → General
     - Ensure "Allow all actions and reusable workflows" is selected
     - Alternatively, ensure at least "Actions created by GitHub" are allowed

  3. **Trigger CI workflow:**
     - Push should automatically trigger the workflow
     - Alternatively, manually trigger via Actions tab → "Run workflow"

  4. **Verify analyze job runs successfully:**
     - Navigate to Actions tab in GitHub
     - Find the latest workflow run
     - Confirm the `analyze` job appears and completes
     - Review analyzer output in job logs

  5. **Review uploaded artifacts:**
     - Download `analyzer-results.log` from the workflow run
     - Download `vulnerability-report.txt` from the workflow run
     - Verify expected content is captured

  6. **Check GitHub Security tab:**
     - Navigate to Security → Code scanning alerts
     - Verify any findings from the analysis appear
     - Review and triage security alerts as needed

  7. **Verify Dependabot configuration (if not already enabled):**
     - Navigate to Security → Settings → Code security and analysis
     - Ensure Dependabot alerts are enabled
     - Ensure Dependabot security updates are enabled
     - Verify `.github/dependabot.yml` is present and valid

  8. **Address any CI failures:**
     - If analyze job fails, review logs and fix issues locally
     - Push fixes and re-trigger CI
     - Repeat until CI passes

  9. **Optional - Phase 2 enforcement:**
     - After successful Phase 1 runs, remove `continue-on-error: true`
     - This will make analysis job mandatory for PRs
     - Update documentation to reflect enforcement status

  **_Requirements: 3.1, 3.2, 3.3, 3.4, 4.1, 4.2, 7.4_**

## Notes

- This is Infrastructure as Code (IaC) configuration - testing is through local validation first, then CI execution
- **All tasks 1-9 can be validated locally without pushing to GitHub**
- Tasks are ordered to add components incrementally without breaking existing builds
- Phase 1 rollout uses `continue-on-error: true` to collect data before enforcement (CI only)
- Security findings fail the analysis job but warnings during build don't block local development
- Analyzer packages use `PrivateAssets="all"` to prevent exposure to consumers
- Dependabot is already configured for security updates (Requirement 3.4 is already satisfied)
- **Task 10 is a manual checklist** - it has no code to implement, only instructions for the user to follow online

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1"] },
    { "id": 1, "tasks": ["2.1", "2.2", "2.3"] },
    { "id": 2, "tasks": ["3.1"] },
    { "id": 3, "tasks": ["3.2", "3.3"] },
    { "id": 4, "tasks": ["4.1", "4.2"] },
    { "id": 5, "tasks": ["5"] },
    { "id": 6, "tasks": ["6.1", "6.2"] },
    { "id": 7, "tasks": ["7"] },
    { "id": 8, "tasks": ["8.1", "8.2"] },
    { "id": 9, "tasks": ["9"] },
    { "id": 10, "tasks": ["10"] }
  ]
}
```
