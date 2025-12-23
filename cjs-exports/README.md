# Getting Started with Jest Testing

This folder contains a minimal Jest testing setup using CommonJS modules. Follow these steps to build and run your first test.

## Prerequisites

- Node.js installed on your system
- npm (comes with Node.js)

## Steps to Build This Test Application

### 1. Initialize Your Project

Change directory 'cjs-exports' and initialize a Node.js project:

```bash
cd cjs-exports
npm init -y
```

### 2. Install Jest

Install Jest as a development dependency:

```bash
npm install --save-dev jest
```

### 3. Configure the Test Script
(This has already been done for you)

Edit your `package.json` to add a test script:

```json
{
  "scripts": {
    "test": "jest"
  }
}
```

### 4. Create Your Source Code
(This has already been done for you)

Create a file `sum.js` with a simple function:

```javascript
function sum(a, b) {
  return a + b;
}

module.exports = sum;
```

### 5. Write Your Test
(This has already been done for you)

Create a test file `sum.test.js`:

```javascript
const sum = require('./sum')

test('adds 1 + 2 to equal 3', () => {
    expect(sum(1, 2)).toBe(3);
});
```

### 6. Run Your Tests

Execute the test suite:

```bash
npm test
```

## Key Concepts

- **Test File Naming**: Jest automatically finds files with `.test.js` or `.spec.js` extensions
- **CommonJS Modules**: This example uses `require()` and `module.exports` syntax
- **Test Structure**: Each test uses the `test()` function with a description and a callback
- **Assertions**: The `expect()` function creates assertions, and `.toBe()` checks for exact equality

## Expected Output

When you run `npm test`, you should see output indicating that your test passed successfully.

## Exercise

Try modifying the test or adding new tests to practice:
- Add more test cases for the `sum` function (e.g., negative numbers, zero)
- Create a new function and write tests for it
