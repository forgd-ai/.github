# AI use policy

This policy covers the use of AI tools, including coding agents, to write or change anything in a forgd-ai repository.

## Allowed

AI tools may write and change code, tests, documentation and configuration in forgd-ai repositories.

## Accountability

- The person who opens a pull request is its author and answers for every line of it, whatever tool produced it.
- A change an AI tool produced is reviewed before merge like any other change. An agent does not merge to a default branch without approval from a reviewer who is not the pull request's author.

## Disclosure

When an AI tool wrote or changed part of a pull request, the Summary of its description says so: name the tool and what it did. The pull request template asks for this.

## Data

- Do not give an AI tool secrets or credentials.
- Client data and personal data go only into tools that forgd has approved for that data and, for client data, that the client's agreement allows.

## Agents in automation

An agent that runs in CI or on a schedule gets the least access its job needs. It does not get write access it does not use, and it cannot change its own instructions without a reviewed pull request.

## Questions

Raise them with the forgd-ai organisation owners.
