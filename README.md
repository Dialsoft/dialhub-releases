# Open Linking Hub downloads

Links an original STS (Synergy Teleconferencing System) with others over the internet. Works with
[DIALSTS](https://dialsoft.com/dialsts/), which runs STS on Windows.

**[Download the setup program, version 0.5.1](https://github.com/Dialsoft/dialhub-releases/raw/main/DIALHUB-Setup-0.5.1.exe)**
| [Manual (PDF)](DIALHUB-Manual.pdf) | [Release notes](RELEASE_NOTES.md)

**This is a test version.** It has linked test copies between two computers. Nobody outside the project has reviewed
its security yet. For Windows 10 and 11, 64-bit. It is not signed, so Windows may ask before it runs: choose
**More info**, then **Run anyway**.

SHA-256 of the setup program: `f2251c480e1feece985f1a0c57bf0a98b16e762e73809de72c23bd2ee142e79f`

## Link your STS

You don't open anything on your router, and nobody can connect to your computer.

1. Register at [dialsoft.com/dialsts](https://dialsoft.com/dialsts/): pick your station number, and get your
   **activation code** and DIALSTS.
2. Install **DIALSTS** and enter the activation code there. Then turn on the **link port** under **Settings**.
3. Install the **Open Linking Hub** from the link above. Its control panel opens in your browser. Make your account;
   it stays on your computer.
4. Choose **Use the code**, paste the same activation code, and choose **Link it**. Leave the other fields as they are.
5. Wait until `Hub Link` has logged on at your STS console. Then type `/*1S` there and press Enter.
6. The hub's operator may have to approve you. **This computer** then shows **linked** and **connected**.
7. At your STS, type `/TN` to go to the network channel, and say hello.

Did a hub's operator send you a **link code** instead? Paste that one in step 4.

In STS commands, write a station number with two digits: `/07/S` shows who is on station 7.

Either code works on one computer only. Get a new one if you move.

![Pasting the link code](docs/join.png)

![Linked and connected](docs/linked.png)

## Run a hub yourself

Choose **Open my hub** on the first page. It asks your router to open the port, checks from outside whether others can
reach you, and says what is left to do if they can't. See **Open your hub** in the manual.

![The hub is open](docs/open.png)

## What is protected

Everything between two computers is encrypted with TLS 1.3, and each side proves who it is. The hub itself can read
what goes to and from an STS, because STS has no encryption of its own. So only join a hub whose operator you trust.

By Marc (Dialsoft) and Claude (Anthropic). STS was made by Lightspeed Electronics. No code of theirs is in the hub.
This repository has downloads only, no source.
