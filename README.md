# 7777 for Claude

This plugin lets Claude open your private AWS databases (RDS, Aurora and ElastiCache) with [7777](https://port7777.com), query them, and close them when it is done.

**This plugin needs version 2 of 7777, which is not released yet.** It does not work with version 1.

## What you need

- A Mac with the 7777 app, version 2, in the Applications folder. 7777 is a paid app with a free trial.
- At least one database added to the app.
- A database client on your computer, such as `psql`, `mysql` or `redis-cli`.
- A database user for Claude. We recommend one that can only read.

The plugin works in Claude Code, and in Cowork when it runs on your computer. It does not work in Claude on the web, which cannot start a program on your computer.

## What you can ask

- "How many orders failed yesterday in the shop database, and why?"
- "Is the new `country` column filled for the users who signed up this week on staging?"
- "Connect the analytics database, I want to open it in TablePlus."

## What it does

The plugin contains two things that you can read in this repository:

- [`.mcp.json`](.mcp.json) starts `7777 mcp`, a program inside the 7777 app. If the app is closed, it opens when Claude uses a tool.
- [A skill](skills/query-private-database/SKILL.md) tells Claude how to use it: ask when it is not sure which database to open, read only by default, and disconnect at the end.

Claude gets three tools:

| Tool | What it does |
| --- | --- |
| `list_databases` | Lists the databases that you added to the app |
| `connect_database` | Makes one of them available on a local port. This starts a small container in your AWS account until the database is disconnected |
| `disconnect_database` | Disconnects it and stops the container |

## Your data

- 7777 does not give Claude your AWS credentials or your database passwords.
- 7777 does not run the queries. Claude runs them with your database client, and the results become part of your conversation with Claude.
- The skill asks Claude to only read, but this is an instruction, not a guarantee. What Claude can do depends on the database user that you give it.
- The plugin itself sends nothing and stores nothing.

## If something doesn't work

- **The 7777 tools are missing:** check that the app is at `/Applications/7777.app`, then restart Claude.
- **AWS asks for an MFA code or a new login:** Claude tells you what to do. Then ask it to continue.
- **Something else:** [open an issue](https://github.com/whilenull/7777-support/issues). Don't include passwords or customer data, because issues are public.
