# Step 00 — Readiness Check Notes

## 1. Reading TypeScript

**Question 1**

`checkStock({ sku: "A-1", quantity: 2.5 }, url)` returns:

```ts
{
  ok: false,
  message: "sku and a positive whole quantity are required"
}
```

Reason: `quantity` 2.5 is not a whole number. The Zod schema uses `.int()`, so validation fails before the API request is sent.

**Question 2**

`fetch()` sends an HTTP request to the stock API.

`await` waits for the fetch Promise to resolve and the response to arrive before the next line executes.

**Question 3**

If the stock service answers 404, the function returns:

```ts
{
  ok: false,
  message: "Stock service answered 404"
}
```

Reason: `res.ok` is false for HTTP status codes outside 200–299.

## 2. HTTP, JSON and APIs

- Status code: `200 OK`
- Content-Type: `application/json; charset=utf-8`
- Default branch: `main`
- A `404 Not Found` status means the requested resource was not found.
- Tested the GitHub API successfully using `curl.exe`.

## 3. SQL Basics

**Query result:**

| name | sales |
|---|---:|
| Karachi Foods | 500 |

- Lahore Traders is excluded because its order total is 50.
- `JOIN` connects customers and orders using `customer_id` and `id`.
- `customers.id` is the Primary Key.
- `orders.customer_id` is the Foreign Key.
- `WHERE` filters records before grouping.
- `SUM()` calculates the total sales.
- `GROUP BY` groups records by customer name.

## 4. Keeping Secrets Safe

- `.dev.vars` is included in `.gitignore`.
- Local development reads `NEON_URL` from `.dev.vars`.
- Production secrets are configured using Cloudflare Workers secrets.
- If a secret is leaked publicly, revoke or rotate it immediately.
- Never commit passwords, API keys, tokens or database connection strings.

## 5. Working with an AI Coding Agent

- OpenCode read `AGENTS.md` and `step-00-readiness-check/README.md`.
- OpenCode correctly explained repository instructions and restrictions.
- No files were edited and no commands were run during the verification session.
- Claude-specific workflow was adapted to OpenCode where possible.
- This is not an official Claude project verification.
- The learner must review all changes before committing or pushing.
- AI agents must not commit or push changes.

## 6. Tool Versions

| Tool | Version |
|---|---|
| Node.js | v26.15.1 |
| npm | 11.21.3 |
| Git | 2.45.2.windows.1 |
| Cloudflare CLI | v1.4.0 |

## 7. Readiness Check Status

| Check | Status | Notes |
|---|---|---|
| Git and GitHub | In Progress | GitHub Desktop installed and repository added; commit, tag and push pending. |
| Terminal | Passed | Commands and environment variables tested. |
| TypeScript | Passed | All three questions answered. |
| HTTP, JSON and APIs | Passed | GitHub API 200 and 404 responses tested. |
| SQL Basics | Passed | SQL query and relationships understood. |
| Keeping Secrets Safe | Passed | `.gitignore` and secret handling checked. |
| Working with Claude | Partial | OpenCode alternative verified; Claude-specific workflow not completed. |

## Reflection

1. **What I learned:** I learned the basics of Git, TypeScript, HTTP, APIs, SQL and keeping secrets safe.

2. **What was hard and how I got past it:** Understanding TypeScript and API responses was challenging. I got past it by following the exercises step by step and checking the actual terminal outputs.

3. **What I will learn next:** I will continue learning MCP server development and practice building AI-powered applications.
