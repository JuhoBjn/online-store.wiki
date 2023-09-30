## Testing strategy

Automated unit tests will be written and run for all backend features. The unit tests will be run as part of the CI/CD pipeline on GitHub Actions, but running them locally during development is recommended.

Automated tests will be written and run for all frontend features. There will be both unit tests and end-to-end tests.

Regression tests will be run as part of the CI/CD pipeline.

## Tools

- [Jest](https://jestjs.io/) and [SuperTest](https://github.com/ladjs/supertest#readme) for backend unit tests
- [Vitest](https://vitest.dev/) for frontend unit tests
- [Cypress](https://www.cypress.io/) for end-to-end tests