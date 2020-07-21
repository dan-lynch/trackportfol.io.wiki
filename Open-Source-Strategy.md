# Open Source Strategy

Currently trackportfol.io is split across several repos, with our _main repo_ not clearly defined and uses encrypted files to remain public.

We should look to more clearly defined the separation between what is open source and what is not.

## Current codebase:

### Public

[Main repo](https://github.com/dan-lynch/trackportfol.io) (Next.js Client, GraphQL, Encrypted DB)

### Private

[Python services](https://github.com/dan-lynch/trackportfolio-py)

[Postgres DB](https://github.com/dan-lynch/trackportfolio-pg)

[Ionic](https://github.com/dan-lynch/trackportfolio-ionic)


I propose we move the GraphQL and DB files out of out main repo, and have one open source repo (Next.js client) that is clearly defined with no encrypted files.

Note: Can still trigger an API deployment using GitHub actions from main public repo - just need to create a deployDB.txt file with a version, and whenever we want to trigger a deployment - just update file (could be a version #?)

Then we either:
- have one repo for everything else (monorepo-style)
- continue having seperate repos for each service (graphql, db, python, app)