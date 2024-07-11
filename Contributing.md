## Setting up the Development Environment

* Make sure you are using the current version of Node.js (JScrewIt may or may not build well with older versions of Node.js).
* Fork the repo on GitHub: https://github.com/fasttime/JScrewIt/fork.
* Clone your fork to your local machine: run `git clone https://github.com/${YOUR_GITHUB_USERNAME}/JScrewIt.git`.
* In the local repo folder, run `npm run build` to install dependencies and build the project (this will take a few minutes).

## Updating dependencies

If the build starts to fail, it's possible that your local dependencies are out of date.

* Delete `node_modules` in the repo folder and in all `packages` subfolders:
  * Bash: `rm -rf node_modules packages/*/node_modules`
  * PowerShell: `rm -Re -Fo node_modules, packages\*\node_modules`
* Rerun `npm run build` and see if it works.

## Adding a feature

### Define the feature

Features are defined as key-value mappings in [src/lib/features.js](../blob/main/src/lib/features.js).
At a minimum, an elementary feature definition should include a `description` and a `check` function.
The full typing of a feature definition value can be seen in [packages/~feature-hub/src/feature.ts](../blob/main/packages/~feature-hub/src/feature.ts) in the type `FeatureInfo`.

### Specify feature compatibility

### Add feature emulation logic