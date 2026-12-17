# Small Change Games: coming-soon page

A one-file "coming soon" page for Small Change Games, drawn as the attract screen of an arcade cabinet on a vector CRT. Drop coins on the title, press start, and land the lander.

**Live:** https://waynelau.github.io/small-change-games/

## Using it

Everything is in `index.html`. There is no build step and nothing to install: open the file in a browser, or upload it to any web host.

`preview.jpg` is the picture that chat apps and social sites show when the link is shared. If the page moves to another address, upload `preview.jpg` beside it and change the address in the `og:image` line near the top of `index.html`.

## Changing it

The settings are at the top of the script inside `index.html`, in the block named `CONFIG`:

- `title`, `kicker`, `message`, `tagline`, `footer`: the words on screen
- `links`: buttons under the message, for example `[{ label: 'DISCORD', href: 'https://discord.gg/your-invite' }]`
- `playable`, `sound`, `remember`: switch off the lander game, the sound, or the remembered coins and best landing
- `mono`, `palette`, `crt`: the look of the screen

## Credits

The wordmark's letterforms are traced from Michroma, © 2011 The Michroma Project Authors, used under the SIL Open Font License 1.1. The licence is in `OFL.txt`.
