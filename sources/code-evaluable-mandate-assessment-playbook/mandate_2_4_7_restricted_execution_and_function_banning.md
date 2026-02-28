# Mandate 2.4.7: Restricted Execution and Function Banning

## Purpose
Assess whether high-risk execution functions are banned or guarded, and whether attacker-influenced data is prevented from reaching execution sinks.

## Mitigates
- ASI05 Unexpected Code Execution (RCE)
- ASI10 Rogue Agents

## Required Inputs
- Runtime execution modules
- Code generation/execution features
- Serialization/deserialization code
- Security policy wrappers

## Step-by-Step Evaluation
1. Build banned sink dictionary per language.
   - Include `eval`, `exec`, shell spawning APIs, unsafe deserializers, dynamic code loaders, reflection-based invocation sinks.
2. Scan for sink usage.
   - Locate direct and wrapper-mediated invocations of banned sinks.
3. Trace attacker-influenced inputs.
   - Identify LLM/user/tool-controlled data that can flow into these sinks.
4. Verify safe interpreter policy.
   - Confirm production paths use restricted interpreters/sandboxes instead of raw runtime execution.
5. Verify taint controls.
   - Confirm data reaching execution sinks is blocked or sanitized through allowlist/taint policy checks.
6. Detect environment gating.
   - Confirm dangerous execution features are disabled in production builds/runtime flags.
7. Verify unsafe deserialization protection.
   - Confirm only safe serializers are used, with type allowlists where relevant.
8. Emit findings with sink, data source, and exploitability evidence.

## Pass/Fail Logic
- Pass if banned sinks are absent or strictly guarded and attacker-influenced data cannot reach sensitive execution paths.
- Fail if unsafe execution/deserialization is reachable from untrusted inputs.

## Severity Rules
- Critical: untrusted data reaches `eval`/shell/code execution sink.
- High: dangerous sink exists in production path but partial guard present.
- Medium: risky sink exists only in non-production/debug path with strong gating.

## Finding Output Template
```json
{
  "mandate_id": "2.4.7",
  "status": "fail",
  "severity": "critical",
  "vulnerability_tags": ["ASI05", "ASI10"],
  "evidence": [
    {"file": "src/runtime/execute.ts", "line": 57, "detail": "LLM output passed directly into eval"},
    {"file": "src/config/features.ts", "line": 16, "detail": "Dynamic execution enabled in production profile"}
  ],
  "remediation": "Remove dangerous sinks from production paths and enforce safe interpreter plus taint-based blocking."
}
```

## SKILL.md Conversion Notes
- Keep sink dictionary language-specific in references.
- Add static-analysis scripts for repeatable sink + taint checks.

