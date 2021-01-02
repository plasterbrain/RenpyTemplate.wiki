# Building your game (*devtools/dev_build.rpy*)
These instructions cover building/uploading your game for desktop platforms using the Windows build/upload scripts in the template folder.

## Setting up distribution builds for fun and profit
In this guide, we'll build a version of the game for Windows/Ubuntu and optionally one for Mac. We'll then push separate Windows, Linux, and Mac versions of the game to Itch and/or Steam, including only the relevant files for each platform (excluding the Python libs for other platforms saves like 40mb! WOW!).

We'll also build the game with the *developer* folder in-tact, so that you'll have access to those tools when testing a compiled version, and so your beta testers (if any) have console access.

### On building for Mac
If you receive email newsletters from any form of indie software company, you probably already know that since Catalina (10.15), macOS will only run apps that are [notarized](https://developer.apple.com/documentation/xcode/notarizing_macos_software_before_distribution). Notarization is a tedious and programmy process that requires a Mac as well as a $99 annual Apple Developer subscription.

"That sucks! How do I get around it?!" you may ask. On itch.io, you are welcome to ignore this requirement and put up a non-notarized Mac version for Mojave (10.14) and earlier. However, this isn't possible on Steam, which as of mid-October 2019 requires Catalina-compatiblity for games to be listed as available on Mac.

I don't as of yet have instructions on the notarization process, but I've left in the basic Mac-specific steps regardless.

## Your first build
If you are not releasing your game on Mac, ignore the "Mac-exclusive" sections.

### Step 1: Settings

#### Required steps
1. Set `build.name` is the name of your project, without spaces or any other special characters.
1. Set your first build version with `config.version` (by updating *version.txt*). `build.version` inherits from this value, and is used for the build folder name if not set, the *Info.plist* file on Mac builds if `CFBundleShortVersionString` is not set, and the web updater.

#### Maybe required steps
1. These guidelines assume you're compiling builds using Ren'Py from the command line (which has a **--dest** flag to set the build destination). If you want to use the Ren'Py launcher instead, and to specify the name of the folder where the builds go, add a line to set `build.destination` to this value.

##### Mac-exclusive
1. `CFBundleShortVersionString` is the public-facing version number. Ensure this is in semver format (e.g. "1.2.3") if you are using some other format for `build.version`.
1. [`CFBundleDevelopmentRegion`](https://developer.apple.com/documentation/bundleresources/information_property_list/cfbundledevelopmentregion) should match your development language/region. If you are not using US English, change the value from the one I have set.
1. `LSMinimumSystemVersion` is set to match Ren'Py's minimum requirements (10.6+). You can delete it, but don't change it to another version unless you know what you're doing.

### Optional steps
1. Set `build.executable_name` to adjust the name of the *.app*, *.exe*, and *.sh* files that launch your game on various platforms.
1. Set `build.directory_name` to change the name of your build folder. The package name (such as "win" or "mac") gets appended to it. If you're using the given build script, the name doesn't matter.

#### Mac builds
1. `CFBundleDisplayName` is the user-facing version of your game's name. If you want to use an explicit name specifically in your *Info.plist* file for some reason, set `CFBundleDisplayName`. `CFBundleName` is limited to 15 characters and only shown to users as a fallback if the display name is missing.
1. [`CFBundleSpokenName`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/TP40009249-SW3) provides a phonetic spelling of your game's name for text-to-speech on macOS 10.10 (Yosemite) and later. Uncomment and set it if you think your game might be mispronounced for users with impaired vision.
1. [`LSApplicationCategoryType`](https://developer.apple.com/documentation/bundleresources/information_property_list/lsapplicationcategorytype) is "Simulation Games" by default, which should be adequate, though there are a few other categories to pick from (including the more general "Games") if needed.
1. [`NSHumanReadableCopyright`](https://developer.apple.com/documentation/bundleresources/information_property_list/nshumanreadablecopyright) lets you add some copyright text. Fun!

[`CFBundleVersion`](https://developer.apple.com/documentation/bundleresources/information_property_list/cfbundleversion) is a private build number. By default, it is set interally by Ren'Py based on the current time. This is because it needs to be incremented with every new upload to the App Store. As such, I would recommend <u>not</u> manually setting this value, unless you want to use your own system to increment the number on each build. The format should be semver, though it is less strict than the public-facing version requirements -- you are allowed to omit sections (e.g. using "10" for "10.0.0") or add extraneous ones, which are ignored.

### Step 2. Organizing files
To decide which files to build and when to build them, we'll need to use `build.classify()`.

As the nature of projects varies widely, pretty much all steps in this section fall under "maybe required," so make sure to read everything carefully.

#### Ignoring/excluding files
In the course of development, you may have accrued some files in your project directory which you don't want to distribute to the public, such as uncompressed files (like *.wav*) that add unnecessary bulk, source files such as Photoshop docs, copyrighted materials you may have saved for reference, any goodies you might want to save for DLC (like character sheets or lossless meta-tagged music files), Git repository files, and *embarrassing-porn-collection-i-use-to-unwind-after-programming.tar.bz*.

You can either move these items outside your project directory or, if that's not possible, as is the case with Git files, classify them as "None" to exclude them from your builds, like this:

```python
build.classify("*.flac", None)
```

Ren'Py has various file patterns it ignores by default, including all the various error and log *txt* files it may have generated for you during development.

The default build settings included will also ignore Git files, OS-generated files (like *.DS_store*), and unused template files from this boilerplate.

##### Recommendations
1. By default, the template uses *version.txt* to populate `config.version` and push uploads with Butler. Do <u>not</u> exclude *version.txt* unless you changed these behaviors!
1. Keep the *developer* folder in the build in order to test the compiled version of the game and to give beta testers console access.
1. If you uncomment the line to ignore *.rpy* scripts, users will have to decompile your scripts using a tool like unrpyc. This may be desirable if you want to keep them from looking for spoilers or editing your scripts.

#### Marking build-specific files (optional)
Ren'Py sorts files for game builds in two layers. The first is lists, which are arbitrarily defined by specifying a second parameter to `build.classify()`.
- "all" for general game files that are distributed regardless of platform
- "renpy" for Ren'Py's engine files (don't touch this one!)
- "windows" for Windows-exclusive files
- "linux" for Linux-exclusive files
- "mac" for Mac-exclusive files
- "android" for Android-exclusive files
- "ios" for iPhone-exclusive files
- "web" for web-exclusive files

For a standard Itch/Steam release, you will not need to use the platform-specific lists Ren'Py provides, as the respective uploading tools work with uncompressed build folders and offer their own, final layer of file classification, which we will be messing with later.

However, you will need to use them if you're building a *.zip* folder, such as when uploading to Game Jolt, or a web/mobile release.

The second layer Ren'Py provides is packages, which contain one or more of the above lists. The packages we will be using include:
- "pc" for Windows/Ubuntu (windows + linux + renpy + all)
- "mac" for Mac (mac + renpy + all)
- "android" for Android (etc...)
- "ios" for iPhone
- "web" for RenPyWeb

While the built-in "markets" package includes the files for all three desktop platforms, building this way causes the Mac version to not have a *Contents/Resources/autorun* directory, instead relying on the directories at the same level as the executable, like the Windows/Linux versions do. This is a little awkward for Mac users and also I'm not sure if it works with notarization.

Again, for a standard Itch/Steam build flow, you will not need to mess with these.

#### Obfuscating your game files (optional)
In addition to ignoring uncompiled *.rpy* files, you can also make use of Ren'Py's basic "archiving" feature to prevent casual snooping in the game directory. `build.archive()` lets you pack files and folders into one big *.rpa*.

1. Use `build.classify()` to sort the files you plan to archive into a custom list. This list should not be one of Ren'Py's built-in packages. The list name will then appear inside the game folder as the name of your archive (e.g. the example below would become "win_bonus.rpa").
	- If you use the name "archive", Ren'Py will add this to the "all" list for you, and you can ignore step 2.
1. Use `build.archive()` to mark the list you just made as an archive, and then sort it into a list for packaging. By default, the archive will go in the "all" list.
```python
## Step 1
build.classify("game/images/ponies/**", "extremely_hardcore_pics")
build.classify("game/images/windows_memes/**", "win_bonus")
build.classify("game/sounds/birds/**", "archive")
## Step 2
# extremely_hardcore_pics.rpa will be in the "all" list
build.archive("extremely_hardcore_pics")
# win_bonus.rpa will only be in packages that use the "windows" list
build.archive("win_bonus", "windows")
# The birds/** files will appear in archive.rpa automatically.
```

##### Recommendations
1. Do not archive the *developer* folder. There's no reason to obfuscate it from yourself and your testers, and you'll need to upload the Steam/Itch command line scripts if you do.
1. Do not archive the *help* folder or anything in it. Only Ren'Py can reference something packed in an *.rpa* archive.
1. Before archiving your game content en masse, you may want to try a test build first, without archives, to see if your file patterns worked as intended. After that, you can uncomment the pattern I have set up to classify all your files under *game.rpa*, or write your own.

### Step 3. Building the game
#### Package formats
For distribution on Steam, Itch, and the like via command line, your game build should be a regular folder, and [not a zipped archive](https://itch.io/docs/butler/single-files.html). This is the default setup for the project template. However, if you're uploading a *.zip* somewhere and need to use the "pc" and "mac" packages, comment out the lines that change the package formats to a directory.

#### Running the build script
If you are publishing to Steam, make sure you have the Steamworks SDK downloaded.

Adjust the variables in *tools/build.ps1*:
1. `Steamworks` - Edit the "c://steamworks/" part to the location of the Steamworks SDK on your computer (or, if you're not pushing to Steam, edit the whole path to wherever you'd like the build folders to end up)
1. `Renpy` - Edit "c://Program Files/RenPy" to point to the location of Ren'Py on your computer
1. `ProjectDir` - Set to the name of your project's directory ("ProjectName" by default)
1. `BuildDir` - Set to match `build.directory_name`.
1. `BuildExe` - Set to match `build.executable_name`.

Run *tools/build.bat* to build from the command line. Ensure that the proper files have been included and that the game runs. 
If you run the game after building, the usual log, persistent, and cache files will be generated. The various build scripts are set to ignore these, just in case.

### Step 4. Uploading the game
#### Configuration & dry run
For each platform, you may need to adjust the excluded file patterns depending on the needs of your game. 
##### Steam settings
If not publishing to Steam, remove the section labeled ":: (Steam) All Builds".

1. Move the *.vdf* files in *tools* to your Steamworks SDK folder, under *ContentBuilder/scripts*.
1. Do a find/replace across the *ContentBuilder/scripts* directory to update the following variables:
	- `{APP ID}` - Your app ID
	- `{Comment}` - A comment for your first build, without quotations.
	- `{STEAMWORKS}` - The location of Steamworks on your computer, without quotations or trailing slash.
	- `{build.directory_name}` - The value of `build.directory_name`.
	- `{build.executable_name}` - The value of `build.executable_name`.
	- `{WINDOWS DEPOT ID}` - Your Windows-exclusive depot ID
	- `{LINUX DEPOT ID}` - Your Linux-exclusive depot ID
	- `{MAC DEPOT ID}` - Your Mac-exclusive depot ID 
1. Adjust the variables in *tools/upload.bat*:
	- `steamworks` - Edit "C:\\steamworks\" to point to the location of the Steamworks SDK on your computer (or, if you're not pushing to Steam, edit the whole path to wherever you'd like the build folders to end up).
	- `steamlogin` - Set to the username of your [Steamworks build account](https://partner.steamgames.com/doc/sdk/uploading#Build_Account).
	- `steampass` - Set to the password of your Steamworks build account.

##### Itch.io settings
If not publishing to itch.io/Itch, remove the sections following the ":: (Itch)" headings.

1. [Download and install Butler and add it to your path.](https://itch.io/docs/butler/installing.html)
1. Adjust the variables in *tools/upload.bat*:
	- itchbuilddir - Set to match `build.directory_name`.
	- itchbuildexe - Set to match `buildexe`
	- itchname - Set to match your Itch.io Username/Project handle.

While Steam has a buffer between pushing a build and publishing it live, itch.io will push your builds live immediately. Therefore you'll want to do a "dry run" to verify your upload settings before pushing a real build.

Run the scripts as-is and then correct any errors that may crop up until you can manage a successful dry run without errors. Each platform should print a list of what files that would have been pushed if the upload was for real. Confirm these lists match your expectations for each platform.

#### Uploading for real
Once you're confident about your upload configuration, you can do it for real this time! To disable dry run:

1. (*tools/win/upload.bat*) Set `itchdry` to an empty string.
1. (*{STEAMWORKS}/ContentBuilder/scripts/app.vdf*) Set `preview` to "0".

Run *upload.bat* one more time. YOU DID IT! YOU'RE A DEVELOPER NOW! Remember to push the build to the live branch on Steam after beta testing.

## Subsequent builds
### Configuration
#### Required steps
1. Ensure `config.version` or `build.version` is incremented with each release. In semantic versioning (e.g. "1.2.3"), the first number denotes a major release, the second a minor update, and the third a maintenance patch.

#### Maybe required steps
##### Mac-exclusive
1. Again, if not set to `build.version`, `CFBundleShortVersionString` needs to be incremented with every new release (i.e. something you would make patch notes for).

#### Optional steps
1. Update the comment in *app.vdf* to reflect this build.

### Build/upload
1. Run the build and upload scripts.
1. Set the upload to the live branch on Steamworks.
1. Happy dance!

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