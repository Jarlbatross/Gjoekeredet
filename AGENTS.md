# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is a D&D campaign management web application ("Gjøkeredets DND-kampanje"). It is currently in a very early stage — the codebase consists of a single static `index.html` landing page and a `README.md` describing the planned tech stack (Vue.js frontend, SQL Server backend).

### Running the application

There is no build system, package manager, or framework scaffolded yet. To serve the static HTML page for development:

```bash
python3 -m http.server 8080 --directory /workspace
```

Then open `http://localhost:8080/` in a browser.

### Lint / Test / Build

No linter, test framework, or build system is configured. These will need to be set up when the Vue.js project is scaffolded.

### Key caveats

- There are no dependencies to install — no `package.json` or `requirements.txt` exists.
- The README mentions plans for Vue.js (client), Axios (HTTP), and SQL Server (database), but none of these are implemented yet.
- The D&D 5e SRD API (`https://www.dnd5eapi.co`) is referenced as an external data source but is not yet integrated.
