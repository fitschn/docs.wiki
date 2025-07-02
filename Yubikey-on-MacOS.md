# GPG: Setup new Mac with existing Yubikey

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

`vi ~/.gnupg/scdaemon.conf`
```
isable-ccid
```

_Do not add the line `pcsc-shared` here, as this would force a PIN entry for each ssh connect._

