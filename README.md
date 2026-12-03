# HEROES Operator PC: releases

Installers for the HEROES front desk app. Each release has:

- `HeroesOperatorSetup-<version>.exe`: the installer (run as an administrator for a first install).
- `latest.json`: a signed manifest. Installed PCs read the latest release's copy to update themselves, and only install an installer whose signature and SHA-256 check out.

The source code is private.