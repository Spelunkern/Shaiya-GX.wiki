# Public test server

Connect your own GX client build to the public test server. This is a test
environment: it may be reset or go offline at any time.

| | |
|---|---|
| Login | `109.121.36.38:31000` |
| World | port `31010` |

## 1. Build the client

```sh
git clone https://github.com/Spelunkern/Shaiya-GX
cd Shaiya-GX
go build -tags vulkan -o "Shaiya GX" ./cmd/shaiya
```

See [Building and testing](Building-and-Testing) for requirements. You also need
the game data folder from a portable download.

## 2. Trust the server certificate

The server uses TLS with its own certificate authority. Create these two files in
the game's `data` folder.

`data/network.json`:

```json
{
  "tls": true,
  "ca_file": "gx-ca.pem",
  "server_name": "109.121.36.38"
}
```

`data/gx-ca.pem` (public certificate):

```text
-----BEGIN CERTIFICATE-----
MIIBSzCB/qADAgECAhEAjwYmNAwwU8fFpVQboEEpaTAFBgMrZXAwJDEiMCAGA1UE
AxMZR1ggcHJpdmF0ZSBkZXZlbG9wbWVudCBDQTAeFw0yNjEyMjIwMTUxMzhaFw0z
MTEyMjIwMTUyMzhaMCQxIjAgBgNVBAMTGUdYIHByaXZhdGUgZGV2ZWxvcG1lbnQg
Q0EwKjAFBgMrZXADIQCeqaSYw85lxrZ8E8vfIGyh/UnHgZvHO+tJZ11N2YiDtaNF
MEMwDgYDVR0PAQH/BAQDAgEGMBIGA1UdEwEB/wQIMAYBAf8CAQAwHQYDVR0OBBYE
FA9a6QOADxkgplKf4JpSDU/iwbCpMAUGAytlcANBAFR/A5oBWq3HMPvNHXqi5f/t
VBm3cy4kJ9CAdx/AEZnX+YiK3PYshk77Nfo6r4ZKRJfOtj7Zp2Dy2HnZeuLh7QQ=
-----END CERTIFICATE-----
```

`network.json` applies to every connection of that data folder; remove it to play
on a local server again.

## 3. Run

```sh
"./Shaiya GX" -login 109.121.36.38:31000 -data /path/to/data
```

## Accounts

The password is the same as the account name.

| Accounts | Contents |
|---|---|
| `max1` – `max100` | Light, five equipped level 60 characters |
| `max101` – `max200` | Fury, five equipped level 60 characters |
| `user1` – `user100` | Empty, create your own characters |

Accounts are shared by everyone: do not store anything you care about, and never
reuse a real password here.
