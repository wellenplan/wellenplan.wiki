# Development 

This outlines the basic development workflow for Wellenplan.

Wellenplan heavily builds on [Directus](https://directus.io/),
so some familiarity with that is assumed.

## Setting up a Development Environment

### Clone the repository

```bash
git clone git@github.com:wellenplan/wellenplan.git
cd wellenplan
```

### Install dependencies

```bash
npm install
```

### Start development services

The development environment uses a containerized postgresql instance:

```bash
# if using docker
docker compose start -d db
# if using containerd/nerdctl
nerdctl compose up -d db
```

### Create the database

```bash
npm run bootstrap
```

### Run the development server

```bash
npm run start
```

## Working with the Development Environment

### Generate Migrations

After you made changes to the database schema, you can update the state file and generate migrations:

```bash
npm run automigrate -- <name>
```

### Loading Extensions in Development

During development you'll wwant to load the extension you're working on directly without having to install
it with npm and without reloading the server.

First, the extensions needs to be continuously built

```bash
cd directus-extension-<name>
npm run build -- --watch
```

Then, you can link to the extension in your wellenplan working copy:

```bash
cd wellenplan/src/extensions/<type>
ln -s ../../../../directus-extension-<name> <name>
```

You can now start the development server and it will reload it's extensions automatically when they change.

```bash
npm run start:dev
```
