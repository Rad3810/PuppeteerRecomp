# Security Policy

## Supported versions

PuppeteerRecomp has no releases yet. Only the `main` branch is supported, and
fixes land there.

## Reporting a vulnerability

Please do not report security problems in a public issue or pull request.

Use GitHub's private vulnerability reporting instead: open the repository's
**Security** tab and choose **Report a vulnerability**. If that button is not
available, contact the repository owner,
[@Rad3810](https://github.com/Rad3810), through GitHub and ask for a private
channel before you share details.

Please include:

- what the problem is and where it is (file, function, commit);
- how to reproduce it, ideally with a small synthetic input;
- what an attacker could do with it.

Never attach game files, executables, firmware, keys or extracted assets to a
report. A reproduction must not need them to be shared.

## Scope

In scope: the code in this repository, for example how the runner handles
command-line arguments, paths, environment variables and file input.

Out of scope: problems in the PS3Recomp SDK itself (report those to that
project), and problems that need a modified copy of the game to trigger.
