---
name: deploy
description: Deploys the current project to Trika and checks the result. Use when the user asks to deploy, publish, ship or host an app on Trika, or asks why a Trika deployment failed.
---

# Deploy to Trika

Deploy with the tools of the `trika` MCP server this plugin starts.

## 1. Check what is being deployed

Trika takes Next.js 16 or newer, Vite, Create React App and plain static sites.
Find the folder that holds the app's `package.json`, or its `index.html` for a
static site. When that is not the repository root, pass it as `rootDirectory`.

## 2. Deploy a preview

Call `deploy` with the project's absolute path as `directory`. It deploys a
preview unless told otherwise. Pass `production: true` only when the user asked
for production; a preview never touches the live site.

The result can be a question instead of a deployment. Nothing has been deployed
then:

- `needsLogin`: the server cannot open a browser. Ask the user to run
  `npx trika-cli@0.50.0 login` in a terminal, then call `deploy` again.
- `needsTeam`: show the teams it lists, ask which one should own the project and
  pass the answer as `team`. Do not pick one for them.
- `needsAdapterChoice`: show the options it lists, ask, and pass the answer as
  `userAdapter`.

## 3. Finish the job

- `missingEnvKeys`: the app reads these and Trika has no value for them. Ask the
  user for each value and whether production should use it too. Save it with
  `set_environment_variable`, passing `target: "preview"` for a value meant only
  for previews: without `target` it goes to production as well. Then deploy again.
  Never invent a value or copy one out of a local `.env` file without asking.
- Lines in `logs` that start with ⚠: pass them on to the user.
- `gitConnection.state` is `available`: ask whether pushes should deploy on their
  own from now on. Call `connect_git_repository` only if they say yes.

Then give the user the `url`.

## When a deployment fails

Read `get_build_logs` for a failed build and `get_runtime_logs` for an app that
deployed but answers with errors. Runtime logs are production's unless you pass
`environment: "preview"`. Say what went wrong in one or two sentences before
changing any code.

A `BUILD_FAILED` answer names the stage in `buildCode`:

- `NEXT_VERSION_UNSUPPORTED`: the app needs Next.js 16 or newer.
- `INSTALL_FAILED`: the dependencies did not install.
- `NO_DEPLOYMENT_STRATEGY`: often the app's own build error. Read the message and
  the log.

If a production deployment broke the live site, offer `rollback_deployment` and
run it only after the user agrees.

## When a newer trika-mcp is out

A result with `updateAvailable` works as usual; a `CLIENT_UPDATE_REQUIRED` error
means this server is too old to deploy. Both say to run `trika-mcp@latest` with
npx, which is for people who set the server up by hand. This plugin starts it, so
ask the user to update the Trika plugin and restart Claude. Do not add a second
server.
