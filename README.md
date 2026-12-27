# Open Linking Hub downloads

Links an original STS (Synergy Teleconferencing System) with others over the internet. Works with
[DIALSTS](https://github.com/Dialsoft/dialsts-releases/releases/latest), which runs STS on Windows.

**[Download the setup program, version 0.3.1](https://github.com/Dialsoft/dialhub-releases/raw/main/DIALHUB-Setup-0.3.1.exe)**
| [Manual (PDF)](DIALHUB-Manual.pdf) | [Release notes](RELEASE_NOTES.md)

**This is a test version.** It has linked test copies between two computers. Nobody outside the project has reviewed
its security yet. For Windows 10 and 11, 64-bit. It is not signed, so Windows may ask before it runs: choose
**More info**, then **Run anyway**.

SHA-256 of the setup program: `0e0572e9f03c942b7a23ecfef88ff25c1031c2bfab94c227428e0b1bdfbc41e6`

## Link your STS to somebody's hub

You need a **link code** and a **station number** from the hub's operator. You don't open anything on your router, and
nobody can connect to your computer.

1. Install **DIALSTS** and choose your station number there, if it asks.
2. In DIALSTS, open **Settings** and turn on the **link port**.
3. Install the **Open Linking Hub** from the link above. Its control panel opens in your browser. Make your account;
   it stays on your computer.
4. Choose **Use the code**, paste your link code, and choose **Link it**. Leave the other fields as they are.
5. Wait until `Hub Link` has logged on at your STS console. Then type `/*1S` there and press Enter.
6. The hub's operator may have to approve you. **This computer** then shows **linked** and **connected**.
7. At your STS, type `/TN` to go to the network channel, and say hello.

A link code works once, on one computer. Ask for a new one if you move.

![Pasting the link code](docs/join.png)

![Linked and connected](docs/linked.png)

## Run a hub yourself

See **Systems on other computers** in the manual. You open one port, TCP 7430, on your router.

## What is protected

Everything between two computers is encrypted with TLS 1.3, and each side proves who it is. The hub itself can read
what goes to and from an STS, because STS has no encryption of its own. So only join a hub whose operator you trust.

By Marc (Dialsoft) and Claude (Anthropic). STS was made by Lightspeed Electronics. No code of theirs is in the hub.
This repository has downloads only, no source.
