# General information

* Goldenage is a full-stack, online activation service for the elderly, made for a course. The client for this project is a group of International Business students. Implementation of the project is done by a group of three software engineering students.
* Client wanted to have application for elder peoples, where they can communicate and join activities based on their interest.
* We are much younger than our target persons so the way we design usability can be way that elderly people won't understand.

# Non functional requirements

* Every critical data transferred encrypted.
* Backend returns only necessery informations for functions.
* App doesn't gather unnecessery informations from user as GDPR demands.

# Functional requirements

See [notes-from-the-kickoff-meeting](https://github.com/JuhoBjn/online-store/wiki/Meetings-with-the-client#notes-from-the-kickoff-meeting) and [GitHub Repo Issues](https://github.com/JuhoBjn/online-store/issues)

# Technology stack

- NodeJS v20
- ExpressJS
- React
- Vite
- MySQL (5.7+)
- S3 compatible object storage (we used MinIO for dev and Cloudflare R2 for staging/prod)
- SMTP server (we used MailDev for dev and MailJet for staging/prod)
