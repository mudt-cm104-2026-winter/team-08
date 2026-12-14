# Changelog

<!-- Every pull request adds one line at the top of "Unreleased":
- what changed, in one sentence (#<pull request number>)
Example:
- Entries can be deleted (#7)
-->

## Unreleased

- README: the image name is olt11/team-08:stage-2 (#<58)
- Docs: architecture.md with a drawing of the stack (#56)
- Docs: operations.md, how to start, stop, check and fix the stack (#54)
- Compose: db starts before app, and app restarts if the database is not ready yet (#50)
- Config: .env.example, the password is required, and How to run it with Compose (#49)
- Database: books are kept in Postgres and survive docker compose down and up (#48)
- Docs: container.md and the Docker way in How to run it (#42)
- CHANGELOG: removed leftover conflict markers (#45)
- Container: a .dockerignore so Git, the venv and secrets stay out of the image (#41)
- Container: a Dockerfile for the app (#40)
- App: books can have an optional note (#2)
- Style: added the bookshop and desk pictures (#31)
- Style: bookshop, desk and bookshelf (#31)
- Page: three columns, a bookshelf and achievements (#29)
- App: books have a status, and finished books earn achievements (#26)
- App: the book list is sorted A-Z by title (#4)
- README: sources and use of AI (#9)
- App: the page shows how many books are on the list (#13)
- App: entries are now books with title and author (#11)
- README: topic is now a reading list (#10)
- README: how we work (#8)
- Start from the repository template