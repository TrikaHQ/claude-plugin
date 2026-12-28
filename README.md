# Trika

Deploy web apps to [Trika](https://trika.sh) from Claude, and manage them once
they are live: domains, environment variables, logs, database, storage, functions
and traffic rules.

The plugin adds two things:

- the `trika` MCP server ([`trika-mcp`](https://www.npmjs.com/package/trika-mcp)
  from npm), which runs on your machine and acts through your Trika account
- a skill, `/trika:deploy`, that takes a project from its folder to a live URL

## Before you start

You need Node.js 22 or newer and a Trika account. Sign in once, in a terminal:

```bash
npx trika-cli@0.50.0 login
```

This opens your browser and keeps the sign-in in `~/.trika/credentials.json`. The
server runs on your computer, so the plugin works in Claude Code and in Cowork on
your computer, not in a chat on the web.

Trika deploys Next.js 16 or newer, Vite, Create React App and plain static sites.

## Try it

- "Deploy this project to Trika and give me the preview URL."
- "Why did my last Trika deployment fail?"
- "Add example.com to this project and tell me which DNS records to set."
- "Show the errors in this project's production logs."

## What it can change

Reading tools only read. Tools that deploy, roll back or delete data are marked
destructive, so Claude can ask you before it runs one. Some changes to a live site
are not marked, such as adding a domain, analytics tags or a search engine's
verification code. Payments, member roles and deleting a project or team are left
out: for those, Claude gives you a link to the dashboard.

## What it sends

Everything goes out under your own Trika account. This is where it goes:

- `https://trika.sh`: what you ask a tool to do, such as an environment variable's
  value, a SQL statement or a domain name. For a deploy, also the project's name,
  folder and framework, the repository URL, branch, commit ID and commit message
  subject from Git, the list of built files, and the error if the build fails.
- `https://ingest.trika.sh`: a deploy's build log.
- `*.r2.cloudflarestorage.com`, the Cloudflare R2 storage Trika uses: the built app,
  the code of a function you deploy, and a build cache that makes the next build
  faster. The cache holds the packages your package manager downloaded, private ones
  included, and the framework's own cache, such as `.next/cache`.
- `https://bymwzjpqfmwsdhtcpgjg.supabase.co`, which runs Trika's sign-in: your
  sign-in's refresh token, when the sign-in has to be renewed.
- your project's own `*.trika.sh` address: the request you ask Claude to send to one
  of your functions, with the project's public key.

Your app is built on your machine, by your own package manager and framework, which
make requests of their own, such as downloading packages. A Next.js deploy also starts
the built app once with Cloudflare's Wrangler, which sends Cloudflare
(`https://sparrow.cloudflare.com`) anonymous usage data, such as a device ID, your OS
and the options used. Running `wrangler telemetry disable` turns that off. That start,
and the check of a function you deploy, fetch `https://workers.cloudflare.com/cf.json`
and send nothing with it.

An `.env` file that is not in Git, and an edit you have not committed to one that is,
stay on your machine. A committed `.env` file is part of the build, so its values can
end up in the built app.

npm serves the `trika-mcp` package the first time the server starts. See the
[privacy policy](https://trika.sh/en/privacy) and the
[terms](https://trika.sh/en/terms).

## If something goes wrong

- **"Not signed in"**: run the sign-in command above, then ask Claude again.
- **The server does not start**: check that `node --version` says 22 or newer.
- **A result says a newer trika-mcp is out**: update this plugin. It starts one
  exact version, and an update brings the next one.

Documentation: <https://trika.sh/en/docs/agents>. Questions: support@trika.sh.
Security reports: security@trika.sh.
