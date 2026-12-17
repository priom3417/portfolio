# 0004: Redis for cache, limits and background jobs

- **Date:** 2026-12-17
- **Status:** accepted

## Context
Emails, page refreshes and retries run in the background. The sending limit of the contact form needs the visitor's IP address, which may be kept for at most 1 hour ([overview §5.9](../00-product/overview.md#59-contact)).

## Options considered
1. **Redis 8 with Laravel Queue.** Free. Entries expire by themselves, and IP addresses stay out of the database and its backups. Cost: one more service to run.
2. **The database for all of it.** Nothing extra to run. Cost: expired entries must be removed by our own job, and IP addresses could end up in a backup.

## Decision
Option 1, for the cache, the sending and login limits, and the queue. The Laravel scheduler starts timed work.

## Consequences
- Every key that contains an IP address has an expiry time of at most 1 hour.
- Redis is not backed up. Nothing that must survive a restart of the server is kept only in Redis: a message is saved in the database before its emails are queued.
- A contact message must not be lost when Redis is down.
