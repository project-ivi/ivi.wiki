We use [Jest](https://facebook.github.io/jest/) for testing.

All test code lives in the `test/` directory. In that directory, child files are used for actual test running. All test files should end in `_test.js` so that jest can see them.

All support code for tests should live in `test/helpers/`. At time of writing, only unit tests for the `evaluate()` function exist, so `helpers/input/` holds sample code input and `helpers/output/` holds proper JSON output to compare against. 

Current test coverage is:

stmts | branch | funcs | lines
---|---|---|---
23% | 25% | 19% | 27% 

All of which are from `evaluate()`. Test coverage is printed at the end of running `jest`

@gjbunyea is in-charge of testing this project. Include him in any relevant discussion.