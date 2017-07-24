If you'd like to help but can't code, we could definitely use some help [documenting features](https://github.com/CDCgov/MicrobeTRACE/wiki/Unwritten-Documentation-Requirements)!

If you'd like to make a contribution to the MicrobeTrace code base, please review the [CDC's Contribution Guidelines](https://github.com/CDCgov/MicrobeTRACE/blob/master/CONTRIBUTING.md).

## Architecture

MicrobeTrace is a desktop application (targeting Windows), based off of the [Electron Boilerplate](https://github.com/szwacz/electron-boilerplate) template.

## Requirements

To develop, you're going to need:

* A Windows machine (note that this does not need to be the machine on which you plan to do the development).
* [git](https://git-scm.com)
* [node](https://nodejs.org/en/) and [npm](https://www.npmjs.com) installed.

## Getting Started

1. [Fork the repository](https://github.com/CDCgov/MicrobeTRACE#fork-destination-box).
2. Clone your fork of the repository. i.e., open a terminal and run `git clone https://github.com/<your-github-username>/MicrobeTRACE.git`
3. Install the dependencies. i.e., `cd MicrobeTRACE & npm install`. This will install around 400MB of files, so please be patient.
4. Run the application. i.e., `npm run`

## Workflow

The relevant files are most likely to be:

* [app/](https://github.com/CDCgov/MicrobeTRACE/tree/master/app)
  * [views/](https://github.com/CDCgov/MicrobeTRACE/tree/master/app/views)*.html
  * [workers/](https://github.com/CDCgov/MicrobeTRACE/tree/master/app/workers)*.html
  * [index.html](https://github.com/CDCgov/MicrobeTRACE/blob/master/app/index.html)
* [src/](https://github.com/CDCgov/MicrobeTRACE/tree/master/src)
  * [app.js](https://github.com/CDCgov/MicrobeTRACE/blob/master/src/app.js)
  * [background.js](https://github.com/CDCgov/MicrobeTRACE/blob/master/src/background.js)
  * [stylesheets/main.less](https://github.com/CDCgov/MicrobeTRACE/blob/master/src/stylesheets/main.less)

**NOTE: app/app.js, app/background.js, and app/stylesheets/main.css are dynamically generated and not stored in the repository, so any changes to these files will not result in viable commits. Please edit src/app.js, src/background.js, or src/stylesheets/main.less instead.**

Edit these files as needed to create the desired changes, and test the changes.

**NOTE: Any changes you make will be available after you refresh the application (`F5`), except for changes to `src/background.js`. Those require a hard relaunch (`Ctrl-C` followed by another `npm run`).**

Once you've gotten the desired changes, commit your edits, push them upstream, and submit a [pull request](https://help.github.com/articles/about-pull-requests/).