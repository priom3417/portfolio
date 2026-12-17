# 0003: PostgreSQL as the database

- **Date:** 2026-12-17
- **Status:** accepted

## Context
Laravel needs a database for content and messages. The analytics tool ([ADR 0009](0009-umami-analytics.md)) also needs one, and supports only PostgreSQL.

## Options considered
1. **PostgreSQL 18.** Free. One database server for both the site and Umami. Built-in text search. Supported until November 2030.
2. **MySQL 9.7 LTS.** Free, and supported until April 2034. Cost: a second database server for Umami.

## Decision
Option 1. The site and Umami each have their own database and their own database user on the same server.

The search of the Blog ([overview §5.7](../00-product/overview.md#57-blog)) uses the text search of PostgreSQL. No separate search service.

## Consequences
- One database server to run, update and back up.
- Development and tests also use PostgreSQL, so that differences between databases do not hide errors.
