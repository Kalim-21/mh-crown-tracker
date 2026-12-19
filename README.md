# Crown Tracker 👑

A free web app that helps you tell whether a Monster Hunter monster is a **big or small gold crown**, by using your hunter as a ruler.

**Live app:** https://mh-crown-tracker.netlify.app/

## The idea

A monster's size on screen depends on how far the camera is, so measuring pixels doesn't work. Your hunter's height never changes, though. Stand right next to a specific spot on the monster and you can measure how tall that spot is *in hunter heights*. A bigger monster puts its landmarks higher relative to your head, a smaller one lower.

Crown Tracker compares that measurement against reference screenshots of **confirmed** gold crowns:
- **Big crown** references = the minimum size of a big gold crown
- **Small crown** references = the maximum size of a small gold crown

## Features

- **Check**: upload a screenshot, tap the hunter's feet, head and the monster's landmarks, get a verdict (big crown likely / small crown likely / borderline / normal). Zoom, pan and a magnifier for precise placement.
- **Compare**: overlay a reference on your screenshot with adjustable transparency, or view both side by side with a guide line.
- **References**: add your own reference photos, create and rename as many landmarks as you want, see the calculated thresholds (average or edge values).
- **Games**: MH World, MH Rise and MH Wilds sections; add any monster yourself.
- **Backup & sharing**: export/import everything or a single monster as a `.json` file.
- **Built-in guide** explaining every feature.
- Works on phone and PC. Nothing to install. Data stays in your browser; screenshots are never saved or uploaded.

## Status

Work in progress. Tested so far on **Kushala Daora** (MH World), where it found a giant gold crown in fewer than 15 attempts. Other monsters still need references, and there will be bugs.

## Tips for good results

1. Use **real, confirmed** big/small crown screenshots as references.
2. Pick landmarks that are easy to find again and stand right next to them.
3. Same spot, same pose (a sleeping monster is ideal), camera behind you and roughly level.
4. Mark every visible landmark on every reference, not just the one your head lines up with.

## How to run

It's a single `index.html` file: open it in a browser, or host it anywhere static (GitHub Pages, Netlify…).

## Contributing

Feedback, ideas and pull requests are welcome! Especially useful:
- Screenshots of confirmed big/small gold crowns next to a hunter, for any monster
- Your results: did the verdict match the crown you got?
- Bug reports and better landmarks for specific monsters

## Credits

Built by Alessio ([@_alessio21_](https://www.instagram.com/_alessio21_/)) with the help of Claude (AI).
The Kushala Daora reference screenshots come from other players' gameplay footage and are not covered by the code license. Monster Hunter is a trademark of Capcom; this is an unofficial fan tool.

## License

Code released under the [MIT License](LICENSE).
