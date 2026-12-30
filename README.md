# KonvaDraw

An Angular and Konva canvas editor experiment. The interface contains controls for adding circles, rectangles, text and images, and the source includes selection and shape-transform code.

## Stack

Angular 12, TypeScript, Konva, NgRx and DevExtreme. See [`package.json`](package.json) for the recorded versions.

## Run locally

From the repository root:

```sh
npm install
npm start
```

The Angular development server normally runs at `http://localhost:4200/`. The project was built with an older Angular toolchain; dependency installation and the commands above have not been verified recently.

## Other commands

- `npm run build` builds the application.
- `npm test` starts the Karma unit tests.
- `npm run e2e` starts the original Protractor end-to-end tests.

Canvas components and services are in [`src/app/modules/canvas`](src/app/modules/canvas).
