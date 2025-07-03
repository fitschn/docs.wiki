We will configure the PIV applet on a Yubikey to use it for Smart Card authentication on a Mac and optional also as SSH key.

## Requirements

* Yubikey with PIV support connected to your Mac
* Homebrew

## Install dependencies

```bash
brew install yubico-piv-tool
```

## Configure certificates

> [!NOTE]
> We will focus on slot 9a (SSH) and slot 9d (Smart card) here.


**Slot 9a - SSH:**

> [!NOTE]
> We are using ECCP384 algorithm for key, as ED25519 isn't supported with our Yubikey firmware

```bash
# Generate a new key
yubico-piv-tool -k -s 9a -a generate --pin-policy=once --touch-policy=never --algorithm=ECCP384 -o /tmp/9a-eccp384-pub.pem

# Self-sign the cert
yubico-piv-tool -a verify-pin -a selfsign-certificate -s 9a --valid-days=7300 -S "/CN=PIV/" -i /tmp/9a-eccp384-pub.pem -o /tmp/9a-eccp384-cert.pem

# And import it to the Yubikey
yubico-piv-tool -k -a import-certificate -s 9a -i /tmp/9a-eccp384-cert.pem
```

**Slot 9d - Smart card:**

> [!NOTE]
> We are using RSA2048 algorithm for key, as we want to use it also for unlocking the login keychain. This wouldn't be possible with another algorithm.

```bash
yubico-piv-tool -k -s 9d -a generate --pin-policy=once --touch-policy=never --algorithm=RSA2048 -o /tmp/9d-rsa2048-pub.pem
yubico-piv-tool -a verify-pin -a selfsign-certificate -s 9a --valid-days=7300 -S "/CN=PIV/" -i /tmp/9a-rsa2048-pub.pem -o /tmp/9d-rsa2048-cert.pem
yubico-piv-tool -k -a import-certificate -s 9d -i /tmp/9d-rsa2048-cert.pem
```