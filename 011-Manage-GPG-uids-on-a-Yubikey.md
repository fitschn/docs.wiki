The first time you create a GPG key, there is one uid created for it, too. But over time, it could be possible that new E-Mail addresses needs to be added or old ones need to be removed. There are a lot of reasons that could require a change.

> [!NOTE]
> After you have added or deleted an uid, you have to export the public key again and re-upload it.
> ```bash
> gpg --armor --export KEYID > your-new-pub-key.pub
> ```

## Requirements

* Configured Yubikey connected to your Mac
* GPG software already installed
* Mac already configured to use the Yubikey / GPG key

## Add an uid

```bash
gpg --edit-key KEYID

gpg> adduid # Answer the questions afterwards
gpg> save
```

## Delete an uid

> [!CAUTION]
> When you select the uid, make sure there is only one uid marked with an asterisk (*).
> You can unmark is again by repeating the uid command.

```bash
gpg --edit-key KEYID

gpg> uid UID_NUMBER # Select the uid you want to delete
gpg> deluid
gpg> save
```