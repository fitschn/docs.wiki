Once a Yubikey is unlocked, the GPG keys, especially the SSH key can be used without any other authentication (this is intentional for our use case). To prevent the system from using the key when nobody is using the Mac, we force a new PIN request after the screen was locked. To do so, we reload the GPG agent, as soon as a "lock screen event" happens.

> [!NOTE]
> At the moment you use the smart card (PIV) feature of your Yubikey, the GPG applet gets reloaded as well
> and requires a PIN the next time you use it.

## Configuration

Get the swift script from the repo, put it in your home directory and compile it:

```bash
mkdir ~/Apps
curl -L https://raw.githubusercontent.com/fitschn/docs/refs/heads/main/yubikey-lock-mac/gpg-agent-reload-on-lock.swift -o ~/Apps/gpg-agent-reload-on-lock.swift
swiftc ~/Apps/gpg-agent-reload-on-lock.swift -o ~/Apps/gpg-agent-reload-on-lock
```

Now we add an auto-start item to our system:

```bash
mkdir ~/Library/LaunchAgents # If it not exists already
curl -L https://raw.githubusercontent.com/fitschn/docs/refs/heads/main/yubikey-lock-mac/custom.user.gpg.reload.plist -o ~/Library/LaunchAgents/custom.user.gpg.reload.plist

# Check the content of the plist file and change your username and script path accordingly,
# before running the next command.

launchctl load -w ~/Library/LaunchAgents/custom.user.gpg.reload.plist
```

When you now lock your screen, the GPG ssh agent is reloaded and requires a PIN the next time the ssh key is used.