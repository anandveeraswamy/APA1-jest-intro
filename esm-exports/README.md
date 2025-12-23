# Getting Started with Jest Testing (ES Modules)

This folder contains a minimal Jest testing setup using ES Modules (ESM). Follow these steps to build and run your first test with modern JavaScript import/export syntax.

## Prerequisites

- Node.js installed on your system (version 14 or higher recommended)
- npm (comes with Node.js)

## Steps to Build This Test Application

### 1. Initialize Your Project

Create a new directory and initialize a Node.js project:

```bash
cd esm-exports
npm init -y
```

### 2. Install Jest

Install Jest as a development dependency:

```bash
npm install --save-dev jest
```

### 3. Configure for ES Modules
(This has already been done for you)

Edit your `package.json` to enable ES Modules and configure the test script:

```json
{
  "type": "module",
  "scripts": {
    "test": "node --experimental-vm-modules ./node_modules/jest/bin/jest.js"
  }
}
```

**Important**: The `"type": "module"` field enables ES Module syntax in your project.

### 4. Create Jest Configuration (Optional)
(This has already been done for you)

Create a `jest.config.cjs` file (note the `.cjs` extension):

```javascript
module.exports = {
  testEnvironment: "node",
};
```

**Note**: Jest configuration must use CommonJS (`.cjs`) even when your project uses ESM.

### 5. Create Your Source Code
(This has already been done for you)

Create a file `sum.js` with a simple function using ES Module export:

```javascript
export function sum(a, b) {
    return a + b;
}
```

### 6. Write Your Test
(This has already been done for you)

Create a test file `sum.test.js` using ES Module import:

```javascript
import {sum} from "./sum.js";

test("adds 1 + 2 to equal 3", () => {
  expect(sum(1, 2)).toBe(3);
});
```

**Important**: Include the `.js` file extension in your import statements when using ES Modules.

### 7. Run Your Tests

Execute the test suite:

```bash
npm test
```

## Key Concepts

- **ES Modules**: This example uses modern `import`/`export` syntax instead of `require()`/`module.exports`
- **Package.json Type Field**: Setting `"type": "module"` enables ESM throughout your project
- **Jest ESM Support**: Requires the `--experimental-vm-modules` flag to work with ES Modules
- **Configuration File**: `jest.config.cjs` uses CommonJS syntax (hence the `.cjs` extension)
- **File Extensions**: Import statements in ESM require explicit `.js` extensions

## Differences from CommonJS

| CommonJS | ES Modules |
|----------|------------|
| `const sum = require('./sum')` | `import {sum} from "./sum.js"` |
| `module.exports = sum` | `export function sum(a, b) {...}` |
| No `"type"` field needed | `"type": "module"` required |
| Simple `jest` command | `node --experimental-vm-modules` flag needed |

## Expected Output

When you run `npm test`, you should see output indicating that your test passed successfully.

## Exercise

Try modifying the test or adding new tests to practice:
- Add more test cases for the `sum` function (e.g., negative numbers, zero)
- Export multiple functions and test them
- Practice both named exports (`export function name()`) and default exports (`export default`)
