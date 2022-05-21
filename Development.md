# Introduction

This outlines the basic development workflow for Wellenplan.

Wellenplan heavily builds on [Directus](https://directus.io/),
so some familiarity with that is assumed.

# Setting up a Development Environment

## Clone the repository

```bash
git clone git@github.com:wellenplan/wellenplan.git
cd wellenplan
```

## Install dependencies

```bash
npm install
```

## Start development services

The development environment uses a containerized postgresql instance:

```bash
# if using docker
docker compose start -d db
# if using containerd/nerdctl
nerdctl compose up -d db
```

## Create the database

```bash
npm run bootstrap
```

## Run the development server

```bash
npm run start
```

# Working with the Development Environment

## Generate Migrations

After you made changes to the database schema, you can update the state file and generate migrations:

```bash
npm run automigrate -- <name>
```
