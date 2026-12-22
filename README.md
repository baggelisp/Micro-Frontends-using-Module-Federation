# Micro front-ends with Module Federation

An Angular 12 workspace that splits one app into independently built and deployed **micro front-ends**, loaded at runtime with **Webpack Module Federation**.

[Live demo](https://amazing-tesla-c93d67.netlify.app/)

## What is inside

```
Angular/projects/
├── host/        shell app: navigation, and loads the remotes at runtime
├── mfe1/        micro front-end 1, built and deployed on its own
├── mfe2/        micro front-end 2, built and deployed on its own
└── shared-lib/  Angular library shared by every app
```

Each app has its own `webpack.config.js`. The host lists `mfe1` and `mfe2` as remotes, so a team can release one micro front-end without rebuilding the others. Shared dependencies such as Angular itself are loaded once.

## Stack

Angular 12 · Webpack 5 Module Federation (`@angular-architects/module-federation`) · Docker · nginx

## Run it

```bash
cd Angular
npm install
npm run run:all      # starts the host and both micro front-ends
```

Or with Docker (one image per app, served by nginx):

```bash
cd Angular
docker-compose up --build
```

## License

MIT
