# Open Linking Hub downloads

**Do you only want to link your own STS?** You don't need this program. Get
[DIALSTS](https://dialsoft.com/dialsts/); see [Link your STS](#link-your-sts) below.

This is the hub that the stations link to. One person runs it, on Windows.

**[Download the setup program, version 0.5.1](https://github.com/Dialsoft/dialhub-releases/raw/main/DIALHUB-Setup-0.5.1.exe)**
| [Manual (PDF)](DIALHUB-Manual.pdf) | [Release notes](RELEASE_NOTES.md)

**This is a test version.** It has linked test copies between two computers. Nobody outside the project has reviewed
its security yet. For Windows 10 and 11, 64-bit. It is not signed, so Windows may ask before it runs: choose
**More info**, then **Run anyway**.

SHA-256 of the setup program: `f2251c480e1feece985f1a0c57bf0a98b16e762e73809de72c23bd2ee142e79f`

## Link your STS

You need DIALSTS only, on Windows 10 or later. You don't open anything on your router.

1. Register at [dialsoft.com/dialsts](https://dialsoft.com/dialsts/). Pick your station number, and get your **activation
   code** and DIALSTS. You supply your own copy of STS.
2. Install DIALSTS and paste the code when it asks for it.
3. Press **Link to the network**. The window shows whether the link is up. If the network is not open yet, it says so and
   keeps trying.
4. In STS, type `/TN` to go to the network channel, and say hello.

Write a station number with two digits in STS commands: `/07/S` shows who is on station 7.

Your code works on one computer, and in one program: with DIALSTS linking by itself, don't paste it into the hub program
too. If you move to another computer, get a new code.

An older system, or a hub operator who sent you a **link code**? See **Join somebody else's hub** in the manual.

## Run the hub

Install the program above and make your account. Then choose **Open my hub** on the first page. It asks your router to open the port, checks from outside whether others can
reach you, and says what is left to do if they can't. See **Open your hub** in the manual.

![The hub is open](docs/open.png)

## What is protected

Everything between two computers is encrypted with TLS 1.3, and each side proves who it is. The hub itself can read
what goes to and from an STS, because STS has no encryption of its own. So only join a hub whose operator you trust.

By Marc (Dialsoft) and Claude (Anthropic). STS was made by Lightspeed Electronics. No code of theirs is in the hub.
This repository has downloads only, no source.
