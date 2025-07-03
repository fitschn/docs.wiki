# GPG: Setup new Mac with existing Yubikey

This will configure the system to use the GPG keys on the Yubikey for Git signing and also ssh. At the same time it's still possible to use the PIV interface of the Yubikey for user login on the Mac.

## Requirements

* Yubikey configured with a GPG key connected to your Mac
* Homebrew

## Install packages

```bash
brew install gnupg pinentry-mac
```

## Configuration

Create directories:

```bash
mkdir ~/.gnupg
chmod 0700 ~/.gnupg
```

Create config files:

`vi ~/.gnupg/gpg.conf`
```
auto-key-retrieve
no-emit-version
```

`vi ~/.gnupg/gpg-agent.conf`
```
default-cache-ttl 600
max-cache-ttl 900
default-cache-ttl-ssh 600
max-cache-ttl-ssh 900
pinentry-program /opt/homebrew/bin/pinentry-mac
use-standard-socket
enable-ssh-support
auto-expand-secmem
no-allow-external-cache
```

> [!NOTE]
> Do not add the line `pcsc-shared` to the file `scdaemon.conf`, as this would force a PIN entry for each ssh connect.

`vi ~/.gnupg/scdaemon.conf`
```
disable-ccid
```

## Import GPG keys

There is no option to extract the public key part directly from the Yubikey. So you have to get the public key from another system or webservice like Github.

Save the public key to a file called `/tmp/my-gpg.pub` and import the key:

```bash
gpg --import /tmp/my-gpg.pub
```

Now we have to trust the key:

```bash
gpg --edit-key KEYID # get the KEYID from "gpg --list-keys"

# optional: select UID you want to trust, if multiple are available
gpg> uid 1
gpg> trust # Choose the highest trust level and confirm
gpg> quit
```

## Configure git signing

Unfortunately, only one GPG key can be configured as signing key for git unless you configure it dynamically via a git pre-commit hook.

```bash
gpg --list-secret-keys --keyid-format=long # get the KEYID
git config --global user.signingkey ABC123DEF4567890
git config --global commit.gpgsign true # Sign all commits by default
```

## Configure ssh

Most of the settings are already in place. We just need to export the SSH auth socket and (re-)start the gpg ssh agent:

```bash
export SSH_AUTH_SOCK=$HOME/.gnupg/S.gpg-agent.ssh # Make sure to add this to your bash/zsh/fish profile
killall gpg-agent
gpgconf --launch gpg-agent
```

The first time you use it, it will ask for the PIN.
