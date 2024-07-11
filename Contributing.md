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

### Specify feature compatibility

### Add feature emulation logic