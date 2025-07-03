We will configure the PIV applet on a Yubikey to use it for Smart Card authentication on a Mac and optional also as SSH key.

## Requirements

* Yubikey with PIV support connected to your Mac
* Homebrew

## Install dependencies

```bash
brew install yubico-piv-tool
```

## Configure certificates

> [!INFO]
> We will focus on slot 9a (SSH) and slot 9d (Smart card) here.

```bash
### SSH
# We are using ECCP384, as ED25519 isn't support with our firmware
yubico-piv-tool -k -s 9a -a generate --pin-policy=once --touch-policy=never --algorithm=ECCP384 -o /tmp/9a-eccp384-pub.pem

# Self-sign the cert
yubico-piv-tool -a verify-pin -a selfsign-certificate -s 9a --valid-days=7300 -S "/CN=PIV/" -i /tmp/9a-eccp384-pub.pem -o /tmp/9a-eccp384-cert.pem

# And import it to the Yubikey
yubico-piv-tool -k -a import-certificate -s 9a -i /tmp/9a-eccp384-cert.pem
```