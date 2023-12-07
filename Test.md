# Automation and Manual Tests

## Automation Testing

###  Testing strategy

Automated tests will be written and run for all backend features. The integration tests will be run as part of the CI/CD pipeline on GitHub Actions, but running them locally during development is recommended.

Automated tests will be written and run for all frontend features. There will be both unit tests and end-to-end tests.

All tests will be run as part of the CI/CD pipeline.

###  Tools

- [Jest](https://jestjs.io/) and [SuperTest](https://github.com/ladjs/supertest#readme) for backend unit tests
- [Vitest](https://vitest.dev/) for frontend unit tests
- [Cypress](https://www.cypress.io/) for end-to-end tests

###  Manually running the automated tests locally

For backend: 

`npm run test:clean` 

For frontend:

```
npm run test
npm run test:e2e
```



## Manual Testing

###  **Case 1 - SUCCESS**

1. Go to website.<br>
2. Click join button on home page.<br>
3. Register user.<br>
4. Get back to home page<br>

expect: user get registered and and use page as registered user

