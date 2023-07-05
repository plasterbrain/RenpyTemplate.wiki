# Managing technical features

It's important to consider what features you want in your game before getting too deep into development, as this will help inform the process and prevent you from having to go back and rework large swathes of code down the line.

### Gameplay features
Sometimes you might want gameplay elements beyond those of the basic "choose-your-own-adventure" visual novel. If so, they likely comprise a lot of what makes your game unique. Even in a demo or prototype, it's important to have at least a rudimentary version of them implemented.

Built into Ren'Py
- Persistent and store variables (e.g., for dating sim affinity or unlocking post-game content)

Available through this template:
- Inventory or accumulated player data

Add on your own:
- Minigames
- Unusual visual novel mechanics
- Frameworks (like [DSE](https://github.com/renpy/dse), [AliceOS](https://aliceos.app/), or RPG systems)

### Stylistic features
Available in this template:
- Character text blips

Add on your own:
- Voice acting

### Accessibility features

Built into Ren'Py:
- Self-voicing
- Choice of default game font, DejaVu Sans, or OpenDyslexic
- Controls accessible through keyboard, touch, gamepad, and mouse

Available through this template:
- Subtitles for important sounds
- Dialogue text box opacity
- Remappable controls

Add on your own:
- Ability to skip QTEs
- Ability to disable screen shaking (for example, by wrapping `hpunch` and `vpunch` in a function that runs based on a setting)
- Gore/adult content filter(s)
- High-contrast mode

### QOL features

Available through this template:
- Screen resolution setting (`persistent.prefs_resolution`), though this feature isn't complex enough to handle changing the aspect ratio in any significant way.
- Option to delete save data and reset preferences

Add on your own:
- Additional keyboard shortcuts

### Third-party API features
A proof of concept or demo version of your game won't need these, but you still might want to keep them in mind while writing and structuring your project.

Built into Ren'Py:
- Steam achievements (note you need Steamworks SDK and an extra script from Pytom for these to work)
- In-app purchases
- Web updater

Available through this template:
- Discord RPC (requires some pip installs for dependencies)

Add on your own:
- Game Jolt achievements
- Google Analytics?
- Custom DRM or license validation
- Crash reporting

## Quick feature DIYs

### Adding a volume slider for custom mixers
If you created any new mixers (for example, for text beeps), you should add a volume slider for each custom mixer, using something like this:
```
hbox:
  label _("Blips Volume")
  bar value MixerValue("blips")
  textbutton _("Mute") alt _("Mute text blips") Preference("mixer blips mute", "toggle")
```

### Adding custom keyboard/mouse commands
The easiest way to add custom key events is using a screen.

```
screen _my_keys():
  key "p" action ShowMenu("preferences")
```
