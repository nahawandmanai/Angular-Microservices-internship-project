# Angular Microservices – Internship Project

Front-end built during a summer internship, using a **micro-frontend architecture** with Angular and Webpack Module Federation.

## Architecture

The workspace contains several Angular projects (see `angular.json`):

| Project | Type | Role | Dev port |
|---|---|---|---|
| `shell` | application | Host application that loads the micro-frontends | 4201 |
| `mfe1` | application | Micro-frontend 1 | 4202 |
| `mfe2` | application | Micro-frontend 2 | 4203 |
| `shared-library` | library | Code shared between the applications | – |

## Tech stack

- Angular 12, TypeScript 4.3, RxJS
- Webpack Module Federation (`@angular-architects/module-federation`)
- Angular Material and CDK, Bootstrap 4, ng-bootstrap
- DevExtreme and Syncfusion grids for data tables
- Karma and Jasmine for unit tests

## Getting started

Prerequisites: Node.js (a version compatible with Angular 12) and npm.

```bash
npm install

# Start the shell and all micro-frontends together
npm run run:all

# Or start one project at a time
npx ng serve shell
npx ng serve mfe1
npx ng serve mfe2
```

Then open http://localhost:4201 to use the shell application.

## Scripts

| Command | Description |
|---|---|
| `npm start` | Serve the default project |
| `npm run build` | Build the workspace |
| `npm run watch` | Build in watch mode (development configuration) |
| `npm test` | Run unit tests with Karma |
| `npm run run:all` | Start all micro-frontends with the Module Federation dev server |
