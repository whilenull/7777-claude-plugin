---
name: query-private-database
description: Query a private AWS database (RDS, Aurora, ElastiCache) that the user added to the 7777 app. Use when the user asks a question about the data in one of these databases, or asks to connect or disconnect one with 7777.
---

# Query a private AWS database with 7777

7777 makes a private AWS database available on a local port. It does not run queries and does not know the password.

If the 7777 tools are not available, the 7777 app is probably not installed in `/Applications`. Tell the user that this plugin needs the app from https://port7777.com, and stop there. Do not try to reach the database another way.

## Steps

1. Call `list_databases`. If several databases could match, ask the user which one. Never choose a production database by guessing.
2. Call `connect_database`, unless the database is already connected. If the result says that it is still connecting, call it again. If it returns an error, follow what the error says.
3. Query the database on the `host` and `port` that the tool returned, with a client that is installed on this computer.
4. Call `disconnect_database` when you are done, only if you connected the database yourself. If it was already connected, the user or another program may be using it.

## Credentials

Use the database user and password that the user gave you, or that the project already uses for this database. If you find none, ask the user which ones to use. Suggest a database user that can only read. Do not look for passwords in AWS or elsewhere on the computer, and never show a password in your answer.

## Read only, unless the user asks for a change

- PostgreSQL: `PGOPTIONS='-c default_transaction_read_only=on' psql -h 127.0.0.1 -p <port> -U <user> <database>`
- MySQL and MariaDB: `mysql -h 127.0.0.1 -P <port> -u <user> -p --init-command='SET SESSION TRANSACTION READ ONLY' <database>`. Use `127.0.0.1`: with `localhost`, the client does not use the port.
- Redis and Valkey: only commands that read. Use `SCAN` instead of `KEYS`, which blocks the server.

Add a `LIMIT` to queries that return rows, and prefer counts and aggregates on large tables. Only read the personal data that the question needs.

If the user asks for a change, show the exact statement and wait for their approval before you run it.

## Connection errors

- The certificate does not match the host name: the client connects to `127.0.0.1`, not to the AWS address. Keep encryption on without checking the name, for example with `sslmode=require` for PostgreSQL.
- The password is refused: tell the user. Do not try other passwords.
