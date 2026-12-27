# Open Linking hub: release notes

## v0.4.1 (2026-12-27) Registered station numbers
> People who registered a station number at dialsoft.com join with their activation code.

- New: **Registered STS stations** under Settings lets them in, with or without your approval.
- New: each number is tied to one computer. A second one with the same number is refused, and you see it in the log.
- New: a new activation code moves a number to another computer and shuts out the old one.
- New: blocked registrations are cut off within an hour. If the registration site is down, nothing changes.
- New: an STS that doesn't use its registered number can't pass anything, and its owner is told why.
- New: a registered station finds the hub again by itself when the hub's address changes.

## v0.3.1 (2026-12-27) Join somebody else's hub
> Two people with an STS can link over the internet: one runs the hub, the other pastes a link code.

- New: **Use a link code** joins an STS or SGS game on this computer to somebody else's hub, encrypted all the way.
  The person who joins doesn't have to open anything on their router.
- New: the link finds out which station number an STS calls itself. Before, it assumed 12.
- New: a clear reason when a link code can't work, such as one that was made while the hub was closed.
- Changed: adding a station asks what it is, because an STS works only as a Bridge.
- Changed: a new STS link starts with 19200 baud, the speed of DIALSTS.
- Tried with two separate computers, each behind a router of its own: chat both ways, who is on, a cut in the internet
  connection, and a restart of the hub.

## v0.2.1 (2026-12-27) A Windows program
> The hub installs on the BBS computer with a setup program and links an original STS there by itself.

- New: Setup and uninstaller. The hub runs in the background with an icon beside the clock, and can start with Windows.
- New: the **This computer** page links an original STS or an SGS game with a form. No files to edit, no link code.
- New: the hub starts closed to other computers. The owner opens and closes it under Settings.
- New: Getting started, and a manual in PDF.
- New: the hub's data folder is private to the Windows user who runs it.
- Changed: a serial line that hangs up at once is tried less and less often.
- Tried with two copies of the original STS in DIALSTS: chat, private messages, who is on, and a restart of the hub.

## v0.1.2 (2026-12-27) SGS games and RipScout
> The original SGS games play through the hub, and RipScout can join it.

- New: `dialhub sgs` links an original SGS game (tried with Wheel of Fish and GameHost). The game becomes a station
  with its own number. Its instructions are corrected, so players see `/45/PG JOIN` and not `/255/JOIN`.
- New: a station can be a game. An STS plays it with `/45/PG JOIN`.
- Fixed: a private message could take an STS caller out of the room lists of other stations.
- Security: who-is-online lists have a limit of their own, so they can't be used to flood other stations.
- Security: removing an administrator also ends their sign-ins, and a second authenticator can't be set while one is on.
- New: tests for the control panel, and the rules of the standard in `docs/SPEC.md`.

## v0.1.1 (2026-12-27) Both STS links
- New: STS network links (`/*nN`) besides STS links (`/*nS`).

## v0.1.0 (2026-12-27) First version
- The hub, its control panel, the library and the STS bridge.
