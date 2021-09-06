## Prerequisites

Installing JIM using plain NodeJS requires some prerequisites, namely:

- git
- nodejs >= 14.0
- further packages, explained in [packages](#Packages).

### Cloning the project

Please make sure git and nodejs >= 14.0 are installed on your system. Then simply clone the repository and install the dependencies, using

```sh
git clone https://github.com/p-fruck/jim
cd jim
npm ci
```

By doing this, all node dependencies are installed on the system.

### Packages

To complete the installation, further system packages are required by the chromium headless browser. A list of required packages for Debian/Ubuntu and Fedora/CentOS based systems can be found in the [puppeteer troubleshooting guide](https://github.com/puppeteer/puppeteer/blob/main/docs/troubleshooting.md#chrome-headless-doesnt-launch-on-unix).

For every other system, e.g. Windows, MacOS or any Unix-like operating system not covered by the puppeteer guide I can and will not provide further installation instructions. Try to install the chromium browser in a 'normal' way without sandboxing, e.g. without flatpak or snap, which should install the required packages on your system.

### Finalize the installation

Now the system should be prepared to launch JIM, except for the configuration. The configuration details are currently listed in the README file. `ROOM_NAME` is the only required variable, but a variety of additional configuration options does exist.

After having defined all configuration options, JIM can be launched using `npm run start`.