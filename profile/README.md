<div align="center">

# Relay4U

**Prospecting data that outgrows spreadsheets — without the schema headaches of a full CRM.**

</div>

## What is it?

Excel gets you started fast, and then quietly punishes you for it. Any cell can hold any value, so a "number" column ends up with `"n/a"` and `1.000,00` and `12/03` sitting side by side. There's no login, so the file gets emailed around and you end up with `leads_final_v2_FINAL.xlsx`, three people editing three different copies, and no idea which one is current. And the data lives in a file — not an API — so it can't be queried, automated, or plugged into anything else without another manual export.

Relay4U keeps the part of spreadsheets people actually like — a fast, editable grid you shape yourself — and fixes the rest. Each **Project** has its own schema of user-defined **Fields** (text, number, integer, or yes/no — with a "required" flag), so a column actually enforces what kind of data goes into it, without forcing everyone into one rigid, org-wide CRM schema. Every project lives behind real per-user authentication (JWT + email verification), so there's one live version of the data instead of files drifting apart in someone's inbox. And because every **Record** is a structured JSON row reachable through a REST API, the data isn't trapped in a file — it can be integrated, automated, or queried the moment it's entered.

In short: define your own columns like you would in a spreadsheet, but get types, multi-user access, and an API for free.

## How it works

1. **Sign up** and verify your email
2. **Create a Project** — a workspace for one prospecting list
3. **Define your Fields** — your own typed columns (text, number, integer, yes/no), in the order you want
4. **Fill in Records** in a spreadsheet-like grid, inline-editable, validated against your field types
5. Your data — and the API behind it — is available immediately, to you and anyone else on the project

## Repositories

| Repo | Description |
|---|---|
| [`prospect-tool-be`](https://github.com/prospect-tool-relay4u-eu/prospect-tool-be) | Spring Boot REST API — auth, projects, fields, records |
| [`prospect-tool-fe`](https://github.com/prospect-tool-relay4u-eu/prospect-tool-fe) | Angular frontend — the project/record editing UI |

## Tech stack

Java 21 · Spring Boot · PostgreSQL · Angular · Docker · Google Cloud Run

## Status

Relay4U is an early-stage MVP under active development. Expect the product name, feature set, and APIs to evolve.

## License

Both repositories are licensed under the [MIT License](https://github.com/prospect-tool-relay4u-eu/prospect-tool-be/blob/main/LICENSE).
