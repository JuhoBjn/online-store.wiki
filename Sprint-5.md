## Roles during the sprint (Rotating)

* Product owner: Jyri Pappinen
* Scrum Master: Juho Björkman

## Planning

* Meeting with IB students
* Implementing features
* Create documentation of the backend API

## Weekly

### 7.11.2023

What was done?
- Review of Sprint 4
- Sprint planning
  - Create issues for the sprint and assign them
- Merged Jyri's branches to main

What will be done?
- Document the backend API
- Implement features

Blockers?
- None

### 14.11.2023

What has been done?
- Added a page for resetting a user's password
- Updated authentication page according to IB students feedback
- Backend friend request functionality + tests
- Updated babel/traverse package to fix a vulnerability
- Fixed a faulty merge in pullrequest #67 that would have deleted some user API endpoints upon merging
- Documented user API endpoints in REST Client file
- Encrypt MySQL connection

What will be done?
- Add user profile page with option to edit profile
  - Separate page for editing profile
  - Gravater for profile pictures
- Add page for events
  - Add group chats for events
- Fix the get all users controller
- Limit get user info
  - Full profile returned only to the owner of the profile
  - Shortened version of other people's profiles
- Event endpoints (CRUD)
- Add sha256 hash of email to user endpoints for Gravatar

Any blockers?
- Time

## Review

- Page for resetting password
- Backend for friend requests and methods for friends
- Small updates here and there

## Retrospective

- Code reviews should be more thorough. Broken code made it through to the main branch.

## Notes

For documentation: We received the Figma design mockup of pages from the IB students on Friday 2023-11-17 at 16:35.