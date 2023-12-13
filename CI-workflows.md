## Overview

Two GitHub Actions CI workflows exist to help with the testing of the code.

## main pull request

**Triggered by**: An incoming pull request to main.

**Actions**: Runs static checks for TypeScript with [ESLint](https://eslint.org/) and for Go with [Staticcheck](https://staticcheck.dev/).

**Results**: Marks to the pull request if all tests passed or if any failed.

## Robot Framework integration tests

**Triggered by**: Manually triggered.

**Actions**: Starts the system and runs the integration tests for the backend.

**Results**: Archived Robot Framework logs.
