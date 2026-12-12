# GitHub Actions Express Demo

A small Express application repository for practising GitHub Actions workflows and automated software delivery.

## What this repository contains

- A minimal Express server in `express-server/`.
- Workflow definitions under `.github/workflows/`.

The workflows are the primary learning artifact. Review the YAML files to see the events, jobs, and commands currently configured; this README does not claim deployment to a production environment.

## Run locally

```bash
cd express-server
npm install
node index.js
```

Check the port configured in `index.js` before opening the application in a browser.

## Scope

This is a learning and demonstration repository. Use repository secrets for any credentials required by a workflow; never commit access tokens or cloud keys.
