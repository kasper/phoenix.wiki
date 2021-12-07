Wiki for Phoenix
================

## Getting Started

Below you will find a basic configuration example. Copy and paste it to `~/.phoenix.js`. When you press the key combination <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd> on your keyboard, the focused window will be moved to the centre of your main screen.

```javascript
Key.on('z', [ 'ctrl', 'shift' ], function () {

  var screen = Screen.main().flippedVisibleFrame();
  var window = Window.focused();

  if (window) {
    window.setTopLeft({
      x: screen.x + (screen.width / 2) - (window.frame().width / 2),
      y: screen.y + (screen.height / 2) - (window.frame().height / 2)
    });
  }
});
```

For more, see the [API documentation](https://github.com/kasper/phoenix/blob/master/docs/API.md) or some [[screenshots|Screenshots]].

## Upgrading

- [[Upgrade from 2.x to 2.2]]

## Examples

Feel free to add your own configuration to show other people the nice things you can do. You can also use GitHub search to find more [examples](https://github.com/search?utf8=✓&q=%22Window.focused%22+filename%3Aphoenix.js).

### Stable (2.2–)

- @nik3daz's [configuration](https://github.com/nik3daz/spin2win) — Xmonad-like experience designed to optimize "Pick a monitor, pick an app, show it there"
- @azamuddin’s [configuration](https://github.com/azamuddin/phoenix/) — based on @kasper’s configuration with modification to resemble those of Vim’s navigation style
- @fabiospampinato’s [configuration](https://github.com/fabiospampinato/phoenix/) — powerful, easy to customize, tuned for web development, adds a space switcher
- @kasper’s [configuration](https://github.com/kasper/.config/blob/master/phoenix/phoenix.js) — chaining window management inspired by @metakirby5’s [configuration](https://github.com/metakirby5/.dots/blob/master/osx/.phoenix.js)
- @alswl’s [configuration](https://github.com/alswl/.oOo./tree/master/mac/phoenix) — TypeScript, work without Alt-Tab, introduction in Chinese: [Windows Management for Hacker](https://blog.log4d.com/2016/04/windows-management-for-hacker/)
- @mafredri’s [configuration](https://github.com/mafredri/phoenix-config/) — in TypeScript using typed [phoenix-typings](https://github.com/mafredri/phoenix-typings/)
- @jasonm23’s [configuration](https://github.com/jasonm23/Phoenix-config/blob/master/phoenix.js.litcoffee) — literate CoffeeScript
- @garrow’s reimplementation of a subset of SizeUp with [phizeup.js](https://github.com/garrow/phoenix-configurations/blob/master/phizeup/phizeup.js) — very vanilla JS
- @purag’s [configuration](https://github.com/purag/.files/blob/master/meat/osx/.phoenix.js) — with window hints (easy focus switching)
- @kgrossjo’s [configuration](https://github.com/kgrossjo/phoenix-config/) — prefix keys inspired by Divvy, and window selection with filtering
- @jakemcc’s [configuration](https://github.com/jakemcc/cljs-phoenix/) — in ClojureScript
- @metakirby5’s [configuration](https://github.com/metakirby5/.dots/blob/master/osx/.phoenix.js) — in CoffeeScript with window chaining, modal (as in modes) keybindings, hinting windows and screens, and readline-like modals to evaluate JavaScript and execute shell commands
- @kemar’s [configuration](https://github.com/kemar/phoenix-mercury-mover/) — prefix keys inspired by MercuryMover
- @sudowork’s [configuration](https://github.com/sudowork/phoenix-mercury-mover/) — fork of @kemar’s configuration, prefix keys inspired by MercuryMover
- @Jaredk3nt’s [configuration](https://github.com/Jaredk3nt/phoenix-padding/) — simple configuration with padded window sizes
- @Mooninaut’s [configuration](https://github.com/Mooninaut/phoenix-move-windows) — moves all windows to configured screens and spaces with a single key binding. In TypeScript using [phoenix-typings](https://github.com/mafredri/phoenix-typings/).
- @Danshan’s [configuration](https://gist.github.com/danshan/a2039396cfa19ec2379a19feacf05dc0) — move windows to different screens and work without Alt-Tab
- @nb’s [configuration](https://github.com/nb/dotfiles/blob/master/phoenix.js) — maximise, move between screens and left/right half, application-specific shortcuts

### Archive (2.0–)

- @shayne’s [configuration](https://github.com/shayne/phonad/) — Xmonad/Amethyst inspired implementation (FlowType, Babel)
- @jasonm23’s [configuration](https://github.com/jasonm23/Phoenix-config/blob/2.0.x/phoenix.js.litcoffee) — literate CoffeeScript
- @watsoncj’s [configuration](https://github.com/watsoncj/phoenix-config/) — grid layout and focus key bindings
- @jiexi’s [configuration](https://github.com/jiexi/.files/blob/master/.phoenix.js) — Windows-like window management bindings

### Archive (1.5)

- @sennah911’s [configuration](https://gist.github.com/sennah911/10012494)
- Anonymous [configuration](https://gist.github.com/anonymous/6dd96345f4a805dc7497) from Gist
- @alswl’s [configuration](https://github.com/alswl/.oOo./blob/0da3c4f1a34fed3e787be617d586d8ec1ee3a0f8/.phoenix.js) work without Alt-Tab, introduction in Chinese: [Windows Management for Hacker](https://blog.log4d.com/2016/04/windows-management-for-hacker/)
- @nylen’s [configuration](https://github.com/nylen/phoenix-config/) — move windows around in grid layouts
- @NsLib’s [configuration](https://github.com/NsLib/phoenix-conf/) — Vim-like modal (also global shortcuts), custom layouts and quick switch windows
