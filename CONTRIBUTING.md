# Contributing to ClawdNet Contracts

Thank you for your interest in contributing to ClawdNet Contracts! This document provides guidelines for contributing to the smart contract codebase.

## Development Environment

### Prerequisites

- [Foundry](https://getfoundry.sh/) - For building, testing, and deploying
- [Git](https://git-scm.com/) - Version control
- [VS Code](https://code.visualstudio.com/) with Solidity extensions (recommended)

### Setup

```bash
# Fork and clone the repository
git clone https://github.com/YOUR_USERNAME/clawdnet-contracts.git
cd clawdnet-contracts

# Install dependencies
forge install

# Build the project
forge build

# Run tests to ensure everything works
forge test
```

## Coding Standards

### Solidity Style Guide

We follow the [Solidity Style Guide](https://docs.soliditylang.org/en/latest/style-guide.html) with these specific requirements:

#### File Structure
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;

// Imports (external first, then internal)
import {OpenZeppelinContract} from "@openzeppelin/contracts/Contract.sol";
import {ILocalInterface} from "./interfaces/ILocalInterface.sol";

/// @title ContractTitle
/// @notice Brief description of the contract's purpose
/// @dev Additional implementation details
contract ContractName {
    // Type declarations
    // State variables
    // Events
    // Errors
    // Modifiers
    // Functions (in order of visibility)
}
```

#### Naming Conventions

- **Contracts**: PascalCase (`IdentityRegistry`)
- **Functions**: camelCase (`newAgent`, `resolveAgentByDomain`)
- **Variables**: camelCase (`agentId`, `agentDomain`)
- **Constants**: SCREAMING_SNAKE_CASE (`AGENT_ID_NONE`)
- **Events**: PascalCase (`AgentRegistered`)
- **Errors**: PascalCase (`DomainAlreadyRegistered`)
- **Modifiers**: camelCase (`onlyAgent`)

#### Function Visibility Order
1. `external`
2. `public`
3. `internal`
4. `private`

#### State Variable Order
1. Constants
2. Immutable variables
3. Storage variables

### Documentation

#### NatSpec Comments
All public functions must include comprehensive NatSpec documentation:

```solidity
/// @notice Register a new agent identity
/// @dev Validates domain uniqueness and address authorization
/// @param agentDomain The unique domain name for the agent
/// @param agentAddress The Ethereum address associated with the agent
/// @return agentId_ The unique identifier for the registered agent
/// @custom:security Only the agentAddress can call this function
function newAgent(string calldata agentDomain, address agentAddress) 
    external 
    returns (uint256 agentId_) {
    // Implementation
}
```

#### Code Comments
- Explain complex logic or business rules
- Document security considerations
- Explain gas optimization choices
- Use `// NOTE:`, `// WARNING:`, `// TODO:` for special cases

### Gas Optimization

- Use `unchecked` blocks for safe arithmetic operations
- Minimize storage reads/writes
- Use events instead of storage for historical data
- Consider memory vs calldata for function parameters
- Pack structs efficiently

Example:
```solidity
// Gas-optimized counter increment
unchecked {
    agentId_ = ++_agentCount;
}
```

### Security Practices

#### Access Control
```solidity
// Always validate authorization
if (msg.sender != agent.addr) {
    revert Unauthorized(msg.sender, agent.addr);
}
```

#### Input Validation
```solidity
// Validate all inputs
if (bytes(agentDomain).length == 0) {
    revert InvalidDomain();
}
```

#### Error Handling
- Use custom errors instead of `require` statements
- Provide meaningful error messages with context
- Include relevant parameters in error data

```solidity
// Good: Custom error with context
error DomainAlreadyRegistered(string domain);

// Bad: Generic revert message
require(condition, "Domain exists");
```

## Testing Standards

### Test Structure

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;

import {Test} from "forge-std/Test.sol";
import {IdentityRegistry} from "../src/IdentityRegistry.sol";

contract IdentityRegistryTest is Test {
    IdentityRegistry public registry;
    address public user = makeAddr("user");
    
    function setUp() public {
        registry = new IdentityRegistry();
    }
    
    function testNewAgent() public {
        // Test implementation
    }
}
```

### Test Coverage Requirements

- **Unit Tests**: Test all public functions
- **Integration Tests**: Test contract interactions
- **Edge Cases**: Test boundary conditions and error cases
- **Gas Tests**: Verify gas consumption for critical functions
- **Fuzz Tests**: Use Foundry's fuzzing for input validation

### Test Naming

- `test<FunctionName>()` for basic functionality
- `test<FunctionName>_Revert<Condition>()` for error cases
- `testFuzz_<FunctionName>()` for fuzz tests
- `test<FunctionName>_<SpecificScenario>()` for edge cases

## Pull Request Process

### Before Submitting

1. **Run the full test suite**:
   ```bash
   forge test
   ```

2. **Check gas usage**:
   ```bash
   forge test --gas-report
   ```

3. **Format code**:
   ```bash
   forge fmt
   ```

4. **Static analysis** (optional but recommended):
   ```bash
   slither .
   ```

### PR Requirements

- [ ] All tests pass
- [ ] Code follows style guidelines
- [ ] New code has corresponding tests
- [ ] Gas usage is reasonable
- [ ] Documentation is updated
- [ ] No breaking changes (or clearly documented)

### PR Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update
- [ ] Performance improvement

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests pass
- [ ] Gas usage analyzed

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No breaking changes
```

## Security Considerations

### Audit Preparation

- Document all external calls
- List assumptions and invariants
- Identify privileged functions
- Document upgrade mechanisms (if any)
- Explain economic incentives and attack vectors

### Common Pitfalls

- Integer overflow/underflow
- Reentrancy attacks
- Front-running vulnerabilities
- Denial of service attacks
- Access control bypasses

## Deployment Guidelines

### Pre-deployment Checklist

- [ ] Comprehensive test coverage
- [ ] Gas optimization review
- [ ] Security audit (for mainnet)
- [ ] Constructor parameters validated
- [ ] Deployment script tested on testnet
- [ ] Verification script prepared

### Deployment Process

1. Deploy on testnet first
2. Verify contract on block explorer
3. Test all functionality
4. Prepare mainnet deployment
5. Execute with multi-sig (for production)

## Communication

### Getting Help

- Create an issue for bugs or questions
- Join our Discord for real-time discussion
- Review existing issues before creating new ones

### Code Review Process

- All PRs require at least one review
- Address all review comments
- Maintain respectful communication
- Consider security implications
- Document decisions for future reference

## Resources

- [Foundry Book](https://book.getfoundry.sh/)
- [Solidity Documentation](https://docs.soliditylang.org/)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts/)
- [Smart Contract Security Best Practices](https://consensys.github.io/smart-contract-best-practices/)

Thank you for contributing to ClawdNet Contracts! 🚀