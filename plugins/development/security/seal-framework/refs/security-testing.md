# Security Testing -- SEAL Framework

## Overview

Security testing aims to ensure smart contracts and applications are resilient to attacks and free from vulnerabilities. SEAL recommends a layered testing strategy: unit tests as the foundation, fuzz testing for edge cases, static analysis for known patterns, integration tests for real-world interactions, and formal verification for mathematical certainty on critical functions.

## Key Principles

- No single testing methodology is sufficient -- use all of them in combination
- For smart contracts: always use unit, integration, fuzz, and static analysis
- Formal verification is dependent on math-heaviness and criticality
- High code coverage is necessary but not sufficient -- mutation testing evaluates test quality
- Testing should be automated and integrated into CI/CD

## Checklist

- [ ] Unit tests with 90%+ line coverage and 100% branch coverage on critical functions
- [ ] Stateful fuzz testing (invariant tests) for all critical system invariants
- [ ] Stateless fuzz tests -- most unit tests should also be fuzz tests
- [ ] Static analysis (Slither and/or Aderyn) run automatically on every PR
- [ ] Formal verification applied to math-heavy or stateless functions
- [ ] Integration / fork tests against real blockchain state
- [ ] Mutation testing run to evaluate test suite quality
- [ ] Coverage analysis to identify untested execution paths
- [ ] Test naming follows descriptive conventions (e.g., `testTransferFailsWhenRecipientIsZeroAddress`)
- [ ] Arrange-Act-Assert pattern used consistently

## Best Practices

### Unit Testing

Test individual functions with known inputs. Cover: happy path, edge cases (zero values, max values), access control, failure cases (reverts), and state changes. Use mocks to isolate from external dependencies, but do not mock in integration tests. Convert unit tests to fuzz tests by parameterizing inputs.

### Fuzz Testing (Stateless and Stateful)

**Stateless fuzzing** supplies random inputs to a single function call. **Stateful fuzzing** (invariant testing) carries state between calls, finding multi-step bugs that stateless testing misses. Define clear invariants: "new tokens minted < inflation rate", "protocol always over-collateralized", "total supply equals sum of all balances". Use `bound()` to constrain inputs to realistic ranges. Use `targetContract()` to focus the fuzzer.

### Static Analysis

Examines code structure without executing it. Detects: reentrancy, integer overflow/underflow, dead code, unused variables, naming violations, logic errors. Run as part of CI -- catches issues before human review. Complement automated findings with manual review.

### Formal Verification

Uses symbolic execution to explore every possible execution path mathematically. Translates code into mathematical models and uses SMT/SAT solvers to prove or disprove properties. Most powerful technique but most time-consuming. Limitations: path explosion in complex contracts, specification must be correct, solver timeouts on complex math.

### Integration / Fork Testing

Fork tests create a local copy of blockchain state at a specific block height. Test against real protocols, oracles, and data. Critical because most security issues arise from unexpected interactions with external systems. Run with `forge test --fork-url <URL>`.

### Mutation Testing

Evaluates test suite quality by introducing small code changes (mutants) and checking if tests catch them. Mutation types: arithmetic operator replacement, relational operator changes, modifier deletion, require statement removal. Achieve high line/branch coverage before running mutation testing. 100% mutation score may not be feasible -- examine each surviving mutant individually.

## Tools & Resources

- **Foundry**: Solidity testing framework with built-in fuzzing -- https://github.com/foundry-rs/foundry
- **Echidna**: Property-based fuzzer for Ethereum -- https://github.com/crytic/echidna
- **Medusa**: Parallel fuzzer -- https://github.com/crytic/medusa
- **Slither**: Static analysis framework -- https://github.com/crytic/slither
- **Aderyn**: Rust-based static analyzer -- https://github.com/Cyfrin/aderyn
- **Solhint**: Solidity linter -- https://github.com/protofire/solhint
- **Halmos**: Symbolic testing for Foundry -- https://github.com/a16z/halmos
- **HEVM**: Haskell EVM with symbolic execution -- https://github.com/ethereum/hevm
- **Certora Prover**: Formal verification -- https://github.com/Certora/CertoraProver
- **Z3**: SMT solver -- https://github.com/Z3Prover/z3
- **SuMo**: Solidity mutation testing -- https://github.com/MorenaBarboni/SuMo-SOlidity-MUtator
- **vertigo-rs**: Mutation testing -- https://github.com/RareSkills/vertigo-rs
- **Gambit**: Mutation testing by Certora -- https://github.com/Certora/gambit
- **Hardhat**: JavaScript/TypeScript testing framework -- https://hardhat.org/

## Common Pitfalls

- Relying solely on unit tests without fuzz testing -- misses edge cases
- Low code coverage creating blind spots that mutation testing can't evaluate
- Mocking external dependencies in integration tests -- defeats the purpose
- Not defining clear invariants before writing fuzz tests
- Running formal verification without correct specifications -- proves wrong properties
- Ignoring mutation testing results ("surviving mutants are fine")
- Not testing access control paths (who can and cannot call each function)

## Source

https://github.com/security-alliance/frameworks/tree/develop/docs/pages/security-testing
