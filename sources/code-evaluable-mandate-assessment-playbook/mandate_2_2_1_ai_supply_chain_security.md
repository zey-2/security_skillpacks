# Mandate 2.2.1: AI Supply Chain Security

## Purpose
Assess whether the codebase enforces secure third-party dependency management, inventory, and vulnerability scanning.

## Mitigates
- ML06 AI Supply Chain Attacks
- LLM03 Supply Chain
- ASI04 Agentic Supply Chain Vulnerabilities
- MCP06 Server Discovery and Verification

## Required Inputs
- Repository root
- Build manifests and lockfiles
- CI/CD workflow files
- Dependency/security policy files

## Step-by-Step Evaluation
1. Discover all dependency ecosystems in the repo.
   - Locate `package*.json`, `pnpm-lock.yaml`, `requirements*.txt`, `poetry.lock`, `Pipfile.lock`, `go.mod`, `go.sum`, `Cargo.toml`, `Cargo.lock`, `pom.xml`, `build.gradle*`, `Gemfile.lock`, `.csproj`, `packages.lock.json`.
2. Build a normalized dependency inventory.
   - Record package name, version constraint, source registry, environment (`prod`/`dev`), and lockfile status.
3. Detect pinning weaknesses.
   - Flag floating versions (`*`, `latest`, open ranges), mutable Git refs, and direct URL installs in production dependencies.
4. Verify inventory artifact generation.
   - Detect SBOM/AIBOM generation (CycloneDX/SPDX tools or scripts) in CI workflows or release scripts.
5. Verify automated vulnerability scans.
   - Detect scanners (`osv-scanner`, `npm audit`, `pip-audit`, `trivy`, `grype`, `snyk`, Dependabot, equivalent).
6. Verify policy enforcement.
   - Confirm CI fails builds on High/Critical findings; flag advisory-only scans.
7. Verify AI/MCP dependency tracking.
   - Confirm MCP servers/plugins/tools appear in inventory and scanning scope.
8. Emit findings with file/line evidence and concrete remediation.

## Pass/Fail Logic
- Pass if all production dependencies are pinned/locked, SBOM/AIBOM is generated, vulnerability scans run automatically, and policy gates enforce failure thresholds.
- Fail if any required control is missing or weak.

## Severity Rules
- Critical: no automated scanning and no lock/pin controls.
- High: scanning exists but not enforced, or multiple unpinned production dependencies.
- Medium: partial ecosystem coverage.

## Finding Output Template
```json
{
  "mandate_id": "2.2.1",
  "status": "fail",
  "severity": "high",
  "vulnerability_tags": ["ML06", "LLM03", "ASI04", "MCP06"],
  "evidence": [
    {"file": ".github/workflows/ci.yml", "line": 38, "detail": "No dependency vulnerability scan step"},
    {"file": "package.json", "line": 19, "detail": "Production dependency uses floating version"}
  ],
  "remediation": "Pin production dependencies and enforce CI vulnerability scan gate."
}
```

## SKILL.md Conversion Notes
- Use this file body directly as workflow content in `SKILL.md`.
- Put trigger wording in SKILL frontmatter `description`.

