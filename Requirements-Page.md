# General information

* Goldenage is a full-stack, online activation service for the elderly, made for a course. The client for this project is a group of International Business students. Implementation of the project is done by a group of three software engineering students.
* Client wanted to have application for elder peoples, where they can communicate and join activities based on their interest.
* We are much younger than our target persons so the way we design usability can be way that elderly people won't understand.

# Technical requirements

The programming language for all parts of the project is JavaScript.

## Frontend
* React 18.2
* Vite 4.4.5
* ESLint 8.45
* Prettier 3
* Vitest 0.34
* Cypress 13.2

## Backend
* Node 20
* Express 4.18
* ESLint 8.49.0
* dbmate 2.6.0
* Jest 29.7.0
* Supertest 6.3.3 

## Database

* MySQL 8

## Cloud

* Render
* Cloudflare R2

# Non functional requirements

* Every critical data transferred encrypted.
* Backend returns only necessery informations for functions.
* App doesn't gather unnecessery informations from user as GDPR demands.

# Functional requirements

### Feature 1 / User Story 1
* Description
* Size (S, M, L, XL)
* Rough designs (if needed)
* Acceptance test - how to test that this implemented
* Link to issue or requirement

#  Technology stack

- NodeJS v20
- ExpressJS
- React
- Vite
- MySQL
- S3 compatible object storage (we used MinIO for dev and Cloudflare R2 for staging/prod)