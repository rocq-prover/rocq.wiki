This page describes the process to sign the macOS installer.

# Overview

The signature is performed on a macOS system run on Apple hardware operated by a human being.
The signature is derived from a certificate that is held encrypted (aka password-protected) on a VM (referred to as “the VM” in the rest of this document).
The VM is part of the Inria-CI infrastructure.

# Prerequisites

Get the credentials:

  - the Inria-CI "password" (see: <https://inria-ci.gitlabpages.inria.fr/doc/page/slaves_access_tutorial/#basics>)
  - the Unix password to log in the VM (you have to ask it via a secured channel to a past release manager)
  - the password of the certificate (same thing)

# Log in

Check that the coq-osx1 slave is running at https://ci.inria.fr/project/coq/slaves, otherwise start it.

## Via SSH (no GUI)

- Make sure to have (SSH) access to the Inria-CI virtual machines (the two following lines are recommended to appear in `~/.ssh/config`, where `<INRIACI-UID>` is the Uid — not the user name — for Inria-CI):

  ```
  Host *.ci
  ProxyCommand ssh <INRIACI-UID>@ci-ssh.inria.fr "/usr/bin/nc `basename %h .ci` %p"
  ```

  You can get this info with your own `<INRIACI-UID>` by clicking the "Connect" button of the "coq-osx1" on https://ci.inria.fr/project/coq/slaves.

- Connect with `ssh ci@coq-osx1.ci` and give the Unix password (the one you got from a past RM) when prompted.

## Via VNC client (GUI)

- Get a VNC client. These instructions should work for TigerVNC version 1.10.1.

- Create an SSH tunnel for the port 5900 (caveat: the Inria-CI documentation says to use the ports 3380 and 3389; these are for RDP, not VNC):

  ```
  ssh -vvvv <INRIACI-UID>@ci-ssh.inria.fr -L 5900:coq-osx1:5900
  ```

  The INRIACI-UID is specific to your Inria CI account (you can get it by going to "My account" when you are logged into https://ci.inria.fr/).

- Run `vncviewer localhost` and provide the Inria-CI "password" (reminder: you can get it on this public wiki page: <https://inria-ci.gitlabpages.inria.fr/doc/page/slaves_access_tutorial/#basics>).

- You should then see a macOS login prompt. Log in the “ci” user account with the Unix password (the one you got from a past RM). Note that the VM's keyboard layout might not be the same as your own keyboard layout (check and possibly modify the keyboard layout in the top-left corner).

# Getting ready

- Download the unsigned `.dmg` or send it via `scp`. Eg:

  ```shell
  wget -O coq-macOS-installer.zip 'https://dev.azure.com/coq/...&%24format=zip'
  unzip coq-macOS-installer.zip
  ```

- Mount it with a double-click (in a GUI) or `hdiutil` in a shell. Eg

  ```shell
  hdiutil attach coq-macOS-installer/coq-8.13.0-installer-macos.dmg
  ```

- Copy the `.app` it contains to `~/coq/bin`. E.g., in a shell, you can run a command like:

  ```shell
  cp -r /Volumes/coq-8.13.0-installer-macos/CoqIDE_8.13.0.app ~/coq/bin
  ls coq/bin
  # CoqIDE_8.13.0.app
  ```

  The directory `bin/` shall contain `CoqIDE_X.X.X.app` and not its `Contents`.
  Shell autocompletion may add a trailing `/` to the source file, resulting in a copy of the contents of the `.app` (which happens to be a directory).

- At this point, you can unmount the `.dmg` with the GUI or the following command in a shell:

  ```shell
  hdiutil detach /Volumes/coq-8.13.0-installer-macos/
  ```

- In a shell, open the `~/coq/` directory and run `. prepare.sh`.

# Sign

- Define the `MACOS_CERTIFICATE_PASSWORD` environment variable to hold the password of the signing certificate (reminder you got this certificate password from a past RM).

  ```shell
  export 'MACOS_CERTIFICATE_PASSWORD=xxxxxxx'
  ```

- Define the `VERSION` variable. The signing script assumes that the application to sign will be `bin/CoqIDE_${VERSION}.app`. If that's not the case, you should fix `prepare.sh`.

  ```shell
  export VERSION=8.13.0
  ```

- Then run `coq_sign`.

  ```shell
  coq_sign
  # Sign the dmg bundle
  # ...
  # bin/CoqIDE_8.13.0.app: signed app bundle with Mach-O thin (x86_64) [fr.inria.coq.coqide]
  ```

Warning: if something goes wrong during this step, the machine will be in a broken state. Please clean it carefully: reset the default keychain to its initial value (`security default-keychain -s "login.keychain"`) and remove the temporary keychain (`security delete-keychain macos-build.keychain`).

# Create the final artifact with the signed app in it

- Run `coq_post_bundle`: this takes some time and leaves the final result in the `./_build` directory.

  ```shell
  coq_post_bundle
  # ..............................................................
  # created: /Users/ci/coq/_build/coq-8.13.0-installer-macos.dmg
  ```

# Test the signature (optional)

- Mount the new `.dmg` bundle in `_build/` and run `codesign`. Check it is happy and unmount the image.

  ```shell
  hdiutil attach _build/coq-8.13.0-installer-macos.dmg
  # ...
  # ... /Volumes/coq-8.13.0-installer-macos
  codesign -dv --verbose=4 /Volumes/coq-8.13.0-installer-macos/CoqIDE_8.13.0.app
  # ...
  # Signature size=8918
  # Authority=Developer ID Application: Fondation Inria (9T7GED4ND7)
  # Authority=Developer ID Certification Authority
  # Authority=Apple Root CA
  # Timestamp=7 Jan 2021, 13:42:48
  # ...
  hdiutil detach /Volumes/coq-8.13.0-installer-macos/
  ```

You can install, but you cannot run the application on this version of macOS (it needs 10.13 or higher and the VM is on macOS 10.12).

# Clean

- Export the result (e.g. by uploading it on a draft release on GitHub or by using a file sharing service or via `scp`).

- Clean the `~/coq` folder (`rm -r _build/ _dmg/ bin/CoqIDE_*.app/`).

- Quit the shell and open a new one and check that your session hasn't been recorded (we don't want to save the password of the certificate into `~/.bash_history`). In principle, it should be the case if you have sourced `prepare.sh` at the beginning. Otherwise, delete `~/.bash_history`.

- Log out from the VM, close the SSH tunnel, etc.
