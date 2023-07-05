# Building your game (*devtools/dev_build.rpy*)
>How to build and upload your game on Windows using the included scripts

## Creating distribution builds for fun and profit 😎
In this guide, we'll build one version of the game with files for both Windows and Linux, and then optionally one for Mac.

We'll then upload separate Windows, Linux, and Mac versions of the game to itch.io/Steam. This is so users only have to download files relevant for their platform (which saves at least 40 MB).

### Should you build your game for Macs?
Starting with macOS Catalina (10.15), macOS by default will only run apps that are [notarized](https://developer.apple.com/documentation/xcode/notarizing_macos_software_before_distribution). Notarization is a tedious and nerdy process that requires owning a physical Mac as well as a $99 annual Apple Developer subscription.

itch.io lets you upload non-notarized game builds compatible with Mojave (10.14) and earlier. Steam, however (as of mid-October 2019), requires notarization for games to be listed as macOS-compatible.

Relatively few of your players will likely be using exclusively macOS, so it may be a practical choice to only release your game for Windows and Ubuntu (Linux).

## Setting up your first build
### Step 0: Setting up Steam uploads
1. On the Steamworks website, set up your account, your game app, a game package, and separate depots for your platforms (Windows/Ubuntu/macOS 10.15+).
1. Download Steamworks SDK and put it somewhere on your computer. Remember this file path, as you will need it for the build scripts.
1. Move the *.vdf* files in *tools* to your Steamworks SDK folder, under *ContentBuilder/scripts*.

### Step 0: Setting up for itch.io uploads
1. [Download and install Butler and add it to your path](https://itch.io/docs/butler/installing.html).


We'll also build the game with the *developer* folder in-tact, so that you'll have access to those tools when testing a compiled version, and so your beta testers (if any) have console access.

### Step 1: Configuration settings
In *version.txt*:
1. If you haven't already, set the **contents** of this file to your current game version (for example, `1.0.0`).
    - It is recommended (required for Mac) to use [*semver*, or "semantic versioning," format](https://www.geeksforgeeks.org/introduction-semantic-versioning/).
    - ⚙️ This is used as part of the default build folder name, *Info.plist* (if `CFBundleShortVersionString` is not explicitly set), and the Ren'Py Web Updater.
    - ⚙️ Updating *version.txt* will set `config.version` and `build.version` automatically.

In *developer/dev_build.rpy*:
1. Set `build.name` to the name of your game.

In *tools/build.ps1*:
1. `Steamworks` - Edit the "c://steamworks/" part to the location of the Steamworks SDK on your computer. If you're not uploading to Steam, you can set this to wherever you want Ren'Py to put your compiled games.
1. `Renpy` - Edit "c://Program Files/RenPy" to point to the location of the Ren'Py program folder on your computer
1. `ProjectDir` - Ensure this matches the name of your game project folder (e.g. "ProjectName").
1. `BuildExe` - Set to match `build.executable_name`.
1. `BuildDir` - Set to match `build.directory_name`.

In *tools/upload.bat*:
1. If not publishing to Steam, remove the section labeled ":: (Steam) All Builds" and ignore the next two entries:
1. `steamlogin` - Set to the username of your [Steamworks build account](https://partner.steamgames.com/doc/sdk/uploading#Build_Account).
1. `steampass` - Set to the password of your Steamworks build account. (Remember not to push this file to a public git repository.)
1. If not publishing to itch.io/Itch, remove the sections following the ":: (Itch)" headings and ignore the below steps.
1. `itchbuilddir` - Set to match `build.directory_name`.
1. `itchbuildexe` - Set to match `buildexe`.
1. `itchname` - Set to match your Itch.io Username/Project handle.

Using a directory-wide find/replace in *{STEAMWORKS}/ContentBuilder/scripts* (Steam only):
1. `{APP ID}` - Your Steam app ID
1. `{Comment}` - A comment for your first build, without quotations.
1. `{STEAMWORKS}` - The location of Steamworks on your computer, without quotations or trailing slash.
1. `{build.directory_name}` - Set to `build.directory_name`.
1. `{build.executable_name}` - Set to `build.executable_name`.
1. `{WINDOWS DEPOT ID}` - Your Windows-exclusive depot ID
1. `{LINUX DEPOT ID}` - Your Linux-exclusive depot ID
1. `{MAC DEPOT ID}` - Your Mac-exclusive depot ID

In *plist.info* (macOS only):
- Use `CFBundleDisplayName` to set the nane of your game app that users will see. *Don't* use `CFBundleName` for this -- it's limited to 15 characters and only shown as fallback.
- [`CFBundleSpokenName`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/TP40009249-SW3) provides a phonetic spelling of your game's name for text-to-speech on macOS 10.10 (Yosemite) and later. Set this value if your game's name is likely to be mispronounced by text-to-speech.
- Ensure `CFBundleShortVersionString` is in semver format if you used some other format for `build.version`.
- [`CFBundleDevelopmentRegion`](https://developer.apple.com/documentation/bundleresources/information_property_list/cfbundledevelopmentregion) should match your development language/region. This project template assumes you're using American/US English.
- I based `LSMinimumSystemVersion` on the minimum supported OS version given in the Ren'Py documentation (10.6). You can delete this key/value pair, but don't change it to another version unless you know what you're doing.
- [`LSApplicationCategoryType`](https://developer.apple.com/documentation/bundleresources/information_property_list/lsapplicationcategorytype) is set to "Simulation Games" by default, which should be adequate, though there are a few other categories to pick from (including the more general "Games") if needed.
- [`NSHumanReadableCopyright`](https://developer.apple.com/documentation/bundleresources/information_property_list/nshumanreadablecopyright) lets you add some copyright text, if you like.
- [`CFBundleVersion`](https://developer.apple.com/documentation/bundleresources/information_property_list/cfbundleversion) is a private build number. By default, it is set interally by Ren'Py based on the current time. This is because it needs to be incremented with every new upload to the App Store. Do <u>not</u> set this value manually, unless you have your own system for incrementing the build number. The format should be semver, though it is less strict than the public-facing version requirements -- you are allowed to omit sections (e.g. using "10" for "10.0.0") or add extraneous ones, which are ignored.

### Step 2. Organizing your game files
Ren'Py uses `build.classify()` to set which files are included in each build.

#### Ignoring files from builds
Classifying files as "None" will ensure they are never included in your compiled game builds:

```python
build.classify("*.flac", None)
```

Some example files you may want to exclude from builds:
- Uncompressed versions of assets (e.g. original audio *.wav* files)
- Source files (e.g. *.psd*)
- Copyrighted materials you were using as placeholders or for reference
- Potential DLC content (e.g. character sheets, lossless meta-tagged music files)
- Original script (*.rpy*) files to prevent players from easily looking at your source files to find secrets or mod the game, as it will force them to use a decompiler tool like unrpyc.

Note that Ren'Py has various file patterns it ignores by default, including all the various error and log *txt* files it generates during development.

Additionally, our project's default build settings ignore Git files, OS-generated files (e.g. *.DS_store*), and unused templates.

#### What not to exclude:

- *version.txt* populates `config.version` *when the game loads* and is used to push uploads with Butler. Don't exclude it unless you changed these behaviors.
- *developer* folder and its contents -- these let you easily test your game from within Steam and give your beta testers easy access to the Ren'Py console. (We will ignore it conditionally in a later step, when we're pushing builds to various platforms.)
- @TODO old rpyc?

### Marking build-specific files
The other use of `build.classify()` is to sort files into lists, which will allow you to quickly include groups of files in specific builds.

Ren'Py has a few built-in lists it sorts to by default, including:
- "all" for general game files that are distributed regardless of platform
- "renpy" for Ren'Py's engine files
- "windows" for Windows-exclusive files
- "linux" for Ubuntu-exclusive files
- "mac" for macOS-exclusive files
- "android" for Android-exclusive files
- "ios" for iOS-exclusive files
- "web" for web-exclusive files

It uses these file lists to populate "packages," including:
- "pc" (windows + linux + renpy + all)
- "mac" (mac + renpy + all)
- "android" (android + renpy + all)
- "ios" (ios + renpy + all)
- "web" (web + renpy + all)

There's also a "markets" package that includes the files for Windows, Linux, and Mac. However, when built this way, your game will not have a macOS *Contents/Resources/autorun* directory. We'll instead be building separate Windows/Linux and macOS packages in order to preserve an ideal directory structure (and so you can easily opt out of a Mac build).

### Obfuscating your game files
The `build.archive()` function packs your game files into one or more *.rpa* "archives" in the final build, which Ren'Py internally unpacks when it runs.

You may want to do this to make the final build folder more organized, release game mods or patches as a single file, or discourage players from snooping through/editing game files.

If you've done some heavy customization to the way your files are classified, you should try running a test build or two before packing things into archives to verify your build code works as intended. For example, separating "demo" versus "full version" content may lead to problems if a file declaring variables used by both gets sorted into the "full version only" file list!

The easiest way to archive files is to classify them into the built-in "archive" list:

```python
build.classify("game/extras/ponies/**", "archive")
```

This will create *archive.rpa* in your build folder. By default, files classified as "archive" are added to all builds.

1. Use `build.classify()` to sort archive files into a custom list. The list name will be used as the name of the *.rpa* file.
1. Use `build.archive()` to mark the list you just made as an archive, and then sort it into a list for packaging. By default, the archive will go in the "all" list.
```python
build.classify("game/images/ponies/**", "pony_list")
# Omitting the second parameter will add "pony_list.rpa" to the "all" list:
build.archive("pony_list")

build.classify("game/images/clippy/**", "win_only_list")
# Our Clippy archive will only be built on Windows packages:
build.archive("win_only_list", "win")
```

#### What not to archive:
Only Ren'Py game files in your *game* folder (your scripts, images, videos, and sounds) should be archived -- not internal files, files meant to be opened by users (such as the *help* folder), or anything a non-Ren'Py program would need to access.

You should also leave the *developer* folder as-is -- there's no reason to obfuscate it from yourself and your testers, and you'll need to update the Steam/itch.io scripts if you do.

### Step 3. Building the game
The project template changes Ren'Py's default packages to use a directory rather than throw everything in a single zip. A single zip folder holding your game is useful for quick, manual uploads, but command-line tools [need an uncompressed folder](https://itch.io/docs/butler/single-files.html) to sort through your build files properly.

> If you're uploading a *.zip* somewhere and need to use Ren'Py's default "pc" and "mac" packages, comment out the lines in *build.rpy* that change the package formats to a directory.

Now let's run *tools/build.bat* in the command line to create a build of your game. Try running the game to verify that the proper files have been included.

Note that running your compiled game will generate Ren'Py's usual persistent, text log, and cache files. You don't have to worry about deleting these, as the build scripts will ignore them automatically.

### Step 4. Preparing to upload your builds
By default, the upload scripts are set to do a dry run, meaning they will simulate uploading your game so you can verify everything is configured correctly without actually uploading anything!

Run the scripts as-is, then correct any errors that may crop up until you can manage a successful dry run without issues. Each platform should print a list of what files will be uploaded for your game. Confirm these lists match your expectations for each platform.

### Step 5. Uploading for real
Once you're confident about your upload configuration, you can disable the dry run settings.

In *tools/win/upload.bat*:
1. `itchdry` - Set this to `""`.

In *{STEAMWORKS}/ContentBuilder/scripts/app.vdf*:
1. `preview` - Set this to to `"0"`.

Now it's time to upload your build for real.
1. Run *upload.bat*.
1. Test the game on Steam!
1. Push the build to the live branch on Steam. (itch.io will make builds live right away.)

## Subsequent builds
1. Ensure `config.version` or `build.version` is incremented with each release. In semantic versioning (e.g. "1.2.3"), the first number denotes a major release, the second a minor update, and the third a maintenance patch.
1. Again, if not set to `build.version`, `CFBundleShortVersionString` needs to be incremented with every new release (i.e. something you would make patch notes for).

1. Update the comment in *app.vdf* to reflect this build.

## Resources
- [Steam hardware survey](https://store.steampowered.com/hwsurvey)
- [Notarizing Mac Applications](https://www.patreon.com/posts/30297261)
- [Ren'Py Distribution Tools (RDT)](https://github.com/UnscriptedVN/rdt)
- [Notarizing your Flash/AIR applications for macOS](https://www.molleindustria.org/blog/notarizing-your-flashair-applications-for-macos/) (the information is pretty generalized)
- [Ren'Py docs: Android](https://www.renpy.org/doc/html/android.html)
- [Ren'Py docs: ChromeOS](https://www.renpy.org/doc/html/chromeos.html)
- [Itch Uploading GUI](https://blendogames.itch.io/blendo-itch-uploader)
- [Itch brand assets and guidelines](https://itch.io/press-kit)
- [Apple branding guidelines](https://developer.apple.com/app-store/marketing/guidelines/) for games releasing on the App Store
