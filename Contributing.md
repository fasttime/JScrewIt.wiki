## Setting up the Development Environment

* Make sure you are using the current version of Node.js (JScrewIt may or may not build well with older versions of Node.js).
* Fork the repo on GitHub: https://github.com/fasttime/JScrewIt/fork.
* Clone your fork to your local machine: run `git clone https://github.com/${YOUR_GITHUB_USERNAME}/JScrewIt.git`.
* In the local repo folder, run `npm run build` to install dependencies and build the project (this will take a few minutes).

## Updating dependencies

If the build starts to fail, it's possible that your local dependencies are out of date.

* Delete your `node_modules` folder:
  * Bash: `rm -rf node_modules`
  * PowerShell: `rm -Re -Fo node_modules`
* Delete `node_modules` folder in `packages`:
  * Bash: `rm -rf packages/*/node_modules`
  * PowerShell: `rm -Re -Fo packages\*\node_modules`
* Rerun `npm run build` and see if it works.