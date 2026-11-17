# Design Document: Static Analysis CI Pipeline

## Overview

This document describes the technical design for integrating self-contained static analysis tools into the CSRakowski.ParallelAsync .NET library's CI pipeline. The solution uses NuGet-based analyzers (Microsoft.CodeAnalysis.NetAnalyzers, SecurityCodeScan) and built-in .NET CLI vulnerability scanning, avoiding managed platforms like CodeQL or SonarCloud as per project requirements.

### Design Goals

1. **Self-Contained**: All analysis runs locally and in CI without external service dependencies
2. **Non-Breaking**: Existing builds continue to succeed; new analysis is additive
3. **Incremental Adoption**: Phased rollout allows tuning before enforcement
4. **OpenSSF Compliant**: Satisfies OpenSSF Best Practices badge static analysis requirement

### Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| NuGet-based analyzers | Self-contained, version-pinned, no external service dependency |
| Warnings-as-errors phased rollout | Prevents breaking existing contributions during transition |
| Separate CI job for analysis | Isolates analysis failures from build/test pipeline during rollout |
| `.editorconfig` for configuration | Already exists in project; standard .NET approach |

---

## Architecture

### Component Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    GitHub Actions Workflow                       │
│  (.github/workflows/dotnetcore.yml)                             │
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │   Build &    │  │    Test      │  │   Static Analysis    │  │
│  │    Test      │  │   (existing) │  │   (new job)          │  │
│  │  (existing)  │  │              │  │                      │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
│                                                │                 │
│                                                ▼                 │
│                                ┌──────────────────────────────┐ │
│                                │   Analysis Artifacts         │ │
│                                │   - analyzer-results.log     │ │
│                                │   - vulnerability-report.txt │ │
│                                └──────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Project Configuration                         │
│                                                                  │
│  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────┐ │
│  │ CSRakowski.      │  │   .editorconfig  │  │ dependabot.yml│ │
│  │ Parallel.csproj  │  │   (analyzer      │  │ (already      │ │
│  │ (Package refs)   │  │   severity)      │  │ configured)   │ │
│  └──────────────────┘  └──────────────────┘  └───────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### Integration Points

1. **Project File** (`CSRakowski.Parallel.csproj`): Package references for analyzers
2. **EditorConfig** (`.editorconfig`): Analyzer rule severity configuration
3. **CI Workflow** (`.github/workflows/dotnetcore.yml`): New analysis job with vulnerability scanning
4. **Documentation** (`README.md`, `CONTRIBUTING.md`): Warning policy documentation

---

## Components and Interfaces

### 1. Analyzer Package References

**Component**: NuGet package references in project file

**Purpose**: Add static analysis capabilities to the build process

**Implementation**:

```xml
<!-- In CSRakowski.Parallel.csproj -->
<ItemGroup>
  <!-- Microsoft's official .NET analyzers -->
  <PackageReference Include="Microsoft.CodeAnalysis.NetAnalyzers" Version="9.0.0">
    <PrivateAssets>all</PrivateAssets>
    <IncludeAssets>runtime; build; native; contentfiles; analyzers</IncludeAssets>
  </PackageReference>

  <!-- Security-focused static analysis -->
  <PackageReference Include="SecurityCodeScan.VS2019" Version="5.0.0">
    <PrivateAssets>all</PrivateAssets>
    <IncludeAssets>runtime; build; native; contentfiles; analyzers</IncludeAssets>
  </PackageReference>
</ItemGroup>
```

**Notes**:
- `PrivateAssets="all"` prevents analyzer packages from being exposed to consumers
- `IncludeAssets` restricts packages to analyzer use only (no runtime dependency)
- NetAnalyzers version 9.0.0 is compatible with all target frameworks (net472, netstandard2.0, net8.0, net10.0)

### 2. Analyzer Severity Configuration

**Component**: `.editorconfig` additions

**Purpose**: Configure which analyzer rules are enabled and their severity

**Implementation**:

Add to existing `.editorconfig`:

```editorconfig
# .editorconfig - Analyzer Configuration

#####################################################
# Microsoft.CodeAnalysis.NetAnalyzers Configuration #
#####################################################

# Enable recommended analyzers (CA rules)
dotnet_analyzer_diagnostic.category-Security.severity = error
dotnet_analyzer_diagnostic.category-Performance.severity = warning
dotnet_analyzer_diagnostic.category-Reliability.severity = warning
dotnet_analyzer_diagnostic.category-Usage.severity = warning
dotnet_analyzer_diagnostic.category-Design.severity = suggestion
dotnet_analyzer_diagnostic.category-Documentation.severity = suggestion

# Specific rule overrides for library patterns
# CA1031: Do not catch general exception types (common in async helpers)
dotnet_diagnostic.CA1031.severity = suggestion

# CA1062: Validate arguments of public methods (handled by caller in many cases)
dotnet_diagnostic.CA1062.severity = suggestion

# CA1716: Identifiers should not match keywords (Parallel.ForEach is acceptable)
dotnet_diagnostic.CA1716.severity = none

# CA2007: Do not directly await a Task (library pattern for ConfigureAwait)
dotnet_diagnostic.CA2007.severity = suggestion

#################################################
# SecurityCodeScan Configuration                #
#################################################

# All security findings as errors during analysis phase
# Note: Will be configured as warnings during build phase initially
dotnet_analyzer_diagnostic.SCS.severity = warning
```

**Severity Strategy**:

| Category | Build Severity | Analysis Job Severity |
|----------|---------------|----------------------|
| Security | warning | error |
| Performance | warning | warning |
| Reliability | warning | warning |
| Usage | warning | warning |
| Design | suggestion | suggestion |

**Rationale**: Security findings fail the dedicated analysis job but don't block local builds during initial rollout, giving maintainers time to address findings.

### 3. CI Workflow Modifications

**Component**: GitHub Actions workflow file

**Purpose**: Add static analysis and vulnerability scanning to CI pipeline

**Target scope**: The CI analyze job analyzes the net8.0 and net10.0 targets only. net472 and netstandard2.0 are not analyzed in CI and must be checked locally. Each target is built with `--framework` because a `TargetFrameworks` override from the command line fails on the dotnet CLI.

**Implementation**:

Add new job to `.github/workflows/dotnetcore.yml`:

```yaml
  # Static Analysis Job
  analyze:
    name: Static Analysis
    runs-on: ubuntu-latest
    needs: build  # Run after successful build

    steps:
      - uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: |
            8.0.x
            10.0.x

      - name: Restore dependencies
        run: dotnet restore

      - name: Run Static Analysis
        run: |
          # Analyze the library for the net8.0 and net10.0 targets only. Each target is built
          # separately with --framework; the first non-zero exit code is kept.
          ANALYSIS_EXIT_CODE=0
          : > analyzer-results.log
          for fw in net8.0 net10.0; do
            dotnet build src/CSRakowski.Parallel/CSRakowski.Parallel.csproj --no-restore --configuration Release \
              --framework "$fw" \
              -p:EnforceCodeStyleInBuild=true \
              -p:TreatWarningsAsErrors=true \
              --warnaserror \
              >> analyzer-results.log 2>&1 || ANALYSIS_EXIT_CODE=$?
          done
          echo "ANALYSIS_EXIT_CODE=${ANALYSIS_EXIT_CODE}" >> $GITHUB_ENV

      - name: Check for Vulnerable Packages
        run: |
          dotnet list src/CSRakowski.Parallel/CSRakowski.Parallel.csproj package --vulnerable \
            > vulnerability-report.txt 2>&1 || true

          # Check if vulnerabilities were found
          if grep -q "has the following vulnerable packages" vulnerability-report.txt; then
            echo "::error::Vulnerable packages detected. See vulnerability-report.txt artifact."
            echo "VULNERABILITIES_FOUND=true" >> $GITHUB_ENV
          fi

      - name: Check for Deprecated Packages
        run: |
          dotnet list src/CSRakowski.Parallel/CSRakowski.Parallel.csproj package --deprecated \
            >> vulnerability-report.txt 2>&1 || true

      - name: Upload Analysis Artifacts
        uses: actions/upload-artifact@v4
        if: always()  # Upload even if analysis fails
        with:
          name: static-analysis-results
          path: |
            analyzer-results.log
            vulnerability-report.txt
          retention-days: 30

      - name: Fail on Security Issues
        if: env.ANALYSIS_EXIT_CODE != '0' || env.VULNERABILITIES_FOUND == 'true'
        run: |
          echo "::error::Static analysis or vulnerability check failed. Review artifacts."
          exit 1
```

**Integration Notes**:
- `needs: build` ensures analysis runs only after successful build
- `|| true` on commands ensures artifact upload happens even on failure
- `if: always()` on artifact upload preserves results for investigation
- Security analyzer warnings (`/warnaserror:SCS`) fail the analysis job

### 4. Non-Breaking Transition Strategy

**Component**: Build configuration options

**Purpose**: Allow existing code to build during transition period

**Implementation**:

Phase 1 (Initial - Non-Blocking):
```yaml
      - name: Run Static Analysis (Phase 1 - Informational)
        continue-on-error: true  # Don't fail the build
        run: |
          dotnet build ...  # Analysis runs but doesn't block
```

Phase 2 (Enforcement):
```yaml
      - name: Run Static Analysis (Phase 2 - Enforced)
        # Remove continue-on-error after addressing findings
        run: |
          dotnet build ...
```

**Suppression Mechanism**:

For existing code with warnings that need time to address:

```csharp
// In source file, suppress specific rule
#pragma warning disable CA1031 // Do not catch general exception types
try
{
    // Code that legitimately catches general exceptions
}
catch (Exception ex)
{
    // Library pattern: catch all for async error handling
}
#pragma warning restore CA1031
```

Or globally in `.editorconfig`:
```editorconfig
[ParallelAsync.cs]
dotnet_diagnostic.CA1031.severity = none
```

---

## Data Models

This feature does not introduce new data models. The configuration is expressed through:

1. **Project file XML**: Package references and build properties
2. **EditorConfig**: Key-value rule severity mappings
3. **YAML workflow**: CI job definitions
4. **Text artifacts**: Log files and vulnerability reports

---

## Correctness Properties

### Property 1: Infrastructure as Code Validation

*For all* configuration files in the CI pipeline (YAML workflows, XML project files, EditorConfig), correctness shall be validated through integration tests and CI execution rather than property-based testing.

This feature consists entirely of Infrastructure as Code (IaC) and declarative configuration:

- **GitHub Actions workflows** (YAML): CI pipeline definitions
- **MSBuild configuration** (XML): Project file package references and build properties
- **EditorConfig** (INI-style): Analyzer rule severity mappings

These are not pure functions with input/output behavior that can be tested with randomized inputs. Instead, correctness is validated through:

1. **Integration tests**: Verifying that the build succeeds, analyzers execute, and vulnerability scanning works (see Testing Strategy section)
2. **Validation checklist**: Manual verification that all configuration elements are in place (see Testing Strategy section)
3. **CI execution**: The workflow itself serves as the validation—if it runs and produces expected artifacts, the configuration is correct

For IaC features, snapshot tests and policy/compliance checks are the appropriate validation mechanisms, not property-based tests.

**Validates: Requirements 1.1, 1.2, 1.3, 2.1, 2.2, 2.3, 3.1, 3.2**

---

## Error Handling

### Build-Time Analysis Errors

| Scenario | Handling | User Impact |
|----------|----------|-------------|
| Security analyzer warning (build) | Logged, doesn't fail build | Contributor sees warning but can build |
| Security analyzer error (analysis job) | Fails analysis job | PR blocked until resolved |
| NetAnalyzer configuration error | Build warning, continues | Invalid ruleset entry logged |
| Missing analyzer package | Build error, clear message | Package restore required |

### Vulnerability Scan Errors

| Scenario | Handling | User Impact |
|----------|----------|-------------|
| Vulnerable package found | Fails analysis job, artifact uploaded | PR blocked, report available |
| Deprecated package found | Warning in report | Informational, doesn't block |
| NuGet feed unavailable | Analysis step fails gracefully | Clear error message, retry suggested |
| No packages found | Success, empty report | Normal for new projects |

### CI Pipeline Errors

| Scenario | Handling | User Impact |
|----------|----------|-------------|
| Analysis job fails | Artifacts uploaded, clear error message | Can review logs to diagnose |
| Artifact upload fails | Job continues, warning logged | Results visible in job output |
| .NET setup fails | Job fails with clear error | Environment issue, not code issue |

---

## Testing Strategy

### Unit Tests

Not applicable for this feature. The components are:
- MSBuild configuration (validated by build success)
- GitHub Actions workflow (validated by CI execution)
- EditorConfig rules (validated by analyzer execution)

### Integration Tests

**Test 1: Analyzer Integration**

Verify analyzers execute during build:

```bash
# Local verification
cd src/CSRakowski.Parallel
dotnet build --configuration Release

# Verify analyzer output in build log
# Expected: CAxxxx warnings appear in output
```

**Test 2: Vulnerability Scanning**

Verify vulnerability commands execute:

```bash
# Local verification
dotnet list package --vulnerable
dotnet list package --deprecated

# Expected: Command succeeds, reports any findings
```

**Test 3: CI Workflow Execution**

Verify GitHub Actions job runs:

1. Push commit to branch
2. Verify `analyze` job appears in workflow
3. Verify artifacts are uploaded
4. Verify job result (pass/fail based on findings)

**Test 4: Non-Breaking Verification**

Verify existing workflow unaffected:

1. Push commit to branch
2. Verify `build` and `test` jobs complete successfully
3. Verify `analyze` job runs independently
4. Confirm build artifacts are produced

### Validation Checklist

- [ ] NetAnalyzers package reference added
- [ ] SecurityCodeScan package reference added
- [ ] EditorConfig includes analyzer rules
- [ ] CI workflow includes analysis job
- [ ] Analysis job uploads artifacts
- [ ] Vulnerability scanning commands execute
- [ ] Security warnings fail analysis job
- [ ] Existing build workflow unchanged
- [ ] Documentation updated with warning policy

---

## Migration and Backward Compatibility

### Phase 1: Informational (Week 1-2)

**Objective**: Collect data without blocking contributions

1. Add analyzer packages to project
2. Add `.editorconfig` configuration
3. Add analysis job with `continue-on-error: true`
4. Review artifacts for findings

**Success Criteria**:
- All existing code builds successfully
- Analysis artifacts generated for every build
- No contributor-facing changes

### Phase 2: Warning Enforcement (Week 3-4)

**Objective**: Block on security findings

1. Remove `continue-on-error` from analysis job
2. Enable `/warnaserror:SCS` for security findings
3. Address or suppress existing findings
4. Update documentation

**Success Criteria**:
- Security findings block PRs
- All warnings have clear resolution path
- Contributors understand warning policy

### Phase 3: Full Enforcement (Week 5+)

**Objective**: Expand enforcement to additional categories

1. Gradually increase severity of additional categories
2. Address findings incrementally
3. Monitor and tune rules

**Success Criteria**:
- All intended rules enforced
- Code quality measurably improved
- OpenSSF badge requirements satisfied

### Rollback Plan

If analysis integration causes issues:

1. **Immediate**: Add `continue-on-error: true` to analysis job
2. **Short-term**: Disable specific problematic rules in `.editorconfig`
3. **Long-term**: Remove analyzer packages if fundamentally incompatible

---

## OpenSSF Best Practices Compliance

This implementation satisfies the following OpenSSF Best Practices badge requirements:

### Static Analysis (Required)

| Requirement | Implementation | Evidence |
|-------------|----------------|----------|
| At least one static analysis tool for the primary language | Microsoft.CodeAnalysis.NetAnalyzers + SecurityCodeScan | Package references in .csproj |
| Analysis runs on every commit | GitHub Actions analyze job | .github/workflows/dotnetcore.yml |
| Findings are tracked | GitHub Actions artifacts, PR checks | Artifact retention, job status |

### Additional Relevant Requirements

| Requirement | Status | Notes |
|-------------|--------|-------|
| Automated test suite | Already satisfied | Existing test project |
| CI system | Already satisfied | Existing GitHub Actions |
| Dependency update automation | Already satisfied | Dependabot configured |

### Badge Application

After implementation:

1. Visit https://www.bestpractices.dev/
2. Submit project: `https://github.com/csrakowski/csrakowski_parallelasync`
3. Complete questionnaire with:
   - Static analysis: "Yes, using Microsoft.CodeAnalysis.NetAnalyzers and SecurityCodeScan"
   - Analysis frequency: "On every commit via GitHub Actions"
   - Public results: "GitHub Actions artifacts and job status"

---

## Appendix A: Analyzer Rules Reference

### Enabled NetAnalyzer Rules

| Rule ID | Category | Severity | Description |
|---------|----------|----------|-------------|
| CA1031 | Design | suggestion | Do not catch general exception types |
| CA1062 | Reliability | suggestion | Validate arguments of public methods |
| CA1716 | Naming | none | Identifiers should not match keywords |
| CA2007 | Reliability | suggestion | Do not directly await a Task |
| CA2100 | Security | error | Review SQL queries for security vulnerabilities |
| CA2149 | Security | error | Do not call dangerous methods in transparent code |
| CA2200 | Usage | warning | Rethrow to preserve stack details |
| CA2201 | Usage | warning | Do not raise reserved exception types |
| CA2208 | Usage | warning | Instantiate argument exceptions correctly |
| CA2219 | Usage | warning | Do not raise exceptions in exception clauses |
| CA2234 | Usage | warning | Pass system URI objects instead of strings |

### SecurityCodeScan Rules

| Rule ID | Severity | Description |
|---------|----------|-------------|
| SCS0001 | error | Command injection vulnerability |
| SCS0002 | error | SQL injection vulnerability |
| SCS0003 | error | XPath injection vulnerability |
| SCS0004 | error | XXE injection vulnerability |
| SCS0005 | warning | Weak random number generator |
| SCS0006 | warning | Weak hashing algorithm |
| SCS0007 | error | Path traversal vulnerability |
| SCS0008 | warning | Insecure deserialization |
| SCS0009 | warning | Cookie without HttpOnly flag |
| SCS0010 | warning | Weak cipher algorithm |

---

## Appendix B: Configuration Files Summary

### Files Modified

| File | Changes |
|------|---------|
| `src/CSRakowski.Parallel/CSRakowski.Parallel.csproj` | Add analyzer package references |
| `.editorconfig` | Add analyzer severity configuration |
| `.github/workflows/dotnetcore.yml` | Add static analysis job |
| `README.md` | Add static analysis documentation |
| `CONTRIBUTING.md` | Add warning policy explanation |

### Files Created

| File | Purpose |
|------|---------|
| (none - all changes are additive to existing files) |

---

## Appendix C: Troubleshooting Guide

### Common Issues

**Issue**: Analysis job fails with "package not found"

**Resolution**:
```bash
# Ensure package restore runs before analysis
dotnet restore
```

**Issue**: Too many warnings during transition

**Resolution**:
```editorconfig
# Temporarily reduce severity
dotnet_analyzer_diagnostic.category-Usage.severity = suggestion
```

**Issue**: Security warning in existing code that's correct

**Resolution**:
```csharp
// Suppress with justification
#pragma warning disable SCS0005 // Intentional use of Random for non-crypto purposes
var random = new Random();
#pragma warning restore SCS0005
```

**Issue**: Vulnerability reported in transitive dependency

**Resolution**:
1. Check if direct dependency has update available
2. If not, add explicit reference to newer version
3. Document exception if no fix available
