This guide will setup a Mac to use an existing Yubikey with configured PIV certs as smartcard for login and other authentication scenarios like sudo.

## Requirements

* Yubikey with configured PIV applet connected to your Mac

## Configuration

```bash
sc_auth identities # List connected smart cards and its hash
sc_auth pair -u mathias -h 47937AF53DD028F1C338DFA6472D5AACD8D5A61E
```

Of course, you can also undo this operation via the unpair command:

```bash
sc_auth unpair -u mathias -h 47937AF53DD028F1C338DFA6472D5AACD8D5A61E
```

Repeat the steps for any additional Yubikey you want to use to login to your Mac.