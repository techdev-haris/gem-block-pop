# Contributing to Gem Block Pop

Use the browser for board logic and a test device for Capacitor changes. Check the source tag when comparing a released APK with `main`.

## Check a change

1. Run `npm ci` and `npm run build`, then start the web game using the README.
2. Start Classic, place a piece and reload. Confirm Continue restores the board and score.
3. Open Adventure Saga and check the first level targets. For changes to power-ups, test both placement and cancellation.
4. Check a narrow portrait viewport. For Android changes, sync the web build and test a debug build on a device. Use test ads only.

## Report a problem

Use the [issue tracker](https://github.com/techdev-haris/gem-block-pop/issues) for a reproducible problem. Explain how to reproduce it. Include the release or commit, device and game mode. For a board issue, include the level or describe the piece and target cells.

Never attach signing keys, passwords, ad account details or real user data. Leave generated Android build folders out of commits.

## Submit a patch

Use a separate branch and keep the change focused. Explain the problem in the pull request, include what you tested and call out anything you could not check. Update the [README](README.md) if the setup or intended behavior changed. Only include material you have permission to share.
