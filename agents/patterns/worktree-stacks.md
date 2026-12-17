# Pattern: a stack per worktree

This is a description, not a file to copy. Build it for a project only when the user asks: it
is a script written for that project's stack.

## The problem

Several agents work at once, each in its own worktree. When the app runs in Docker with a
database, they fight over the same ports, containers and data. One agent's restart kills
another's test run, and a migration on one branch breaks the database of another.

## The shape that works

One script, run from a worktree, gives the worktree a **slot**: a small number that is its own.

- **Ports:** the default ports plus 100 × the slot number. Slot 2 runs the API on 8280 when the
  default is 8080.
- **Containers and data:** a Compose project name per slot (`myapp-slot2`), so containers,
  volumes and the database are the slot's own.
- **Config:** the script writes the slot's `.env` files and prints the URLs to use.
- **Seed:** `--seed` waits for the API's health endpoint, then fills the slot with test members
  and their data **through the API**, never with SQL. Seeding through the API keeps working when
  the schema changes.
- **Close:** `--down` deletes the slot's containers, images and database.
- **Point at another slot:** an option makes this worktree's clients call another worktree's API.
  In a parent-issue flow, the client sub-issues then share the parent's API.

## Rules for agents

Put these in the project's agent instructions next to the script:

- Before you start anything in a worktree, run the slot script, and use the URLs it prints.
- Stop only what this worktree started. Never stop another slot's containers or processes, and
  never free a port by killing what holds it.
- Close the slot when the work is done (the pull request is open and CI passed). Don't leave a
  stack running for the user; start it again when they ask to see the work.

## Checking migrations with test data

A branch that changes the data model must show that its migrations move existing data. The test
data must go in on `<main>`'s schema, before the branch's migrations run:

1. Seed the slot while the new worktree is still at `origin/<main>`, before the first code change.
2. Every later start of the branch's API then migrates that data.

A migration that fails on the seeded data is a bug to fix. Wiping the database hides it, and a
deployed database upgrades in place.
