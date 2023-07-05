# Getting started
Welcome to the downright *inexcusably* excessive documentation for this Ren'Py template. Fine-tuning a Ren'Py project is often like defusing a bomb, so read at least some of this carefully!

## Some wiki formatting
To keep things as clear as possible for those with little background in coding, I've tried to follow some consistent, if arbitrary, formatting rules:

- Variables, keys, and functions &mdash; `config.version` (code)
- File names, folders, and extensions &mdash; *config.rpy* (italics)
- Parameter names &mdash; **should_reload** (bold)
- Variable/parameter values &mdash; True (plaintext)

## Intalling & starting a project
Project sort of works like the default setup you get when you create a new visual novel in the launcher but *way* more complex.

You'll see it's a folder with scripts, config files, and some directories:

- *ProjectTemplate*
	-  *ProjectName* &mdash; Ren'Py project folder. Rename this!
		- *game* &mdash; folder for game scripts, images, videos, and sounds
		- *help.html* &mdash; your [game manual](/Manual)
		- *help* &mdash; assets for the manual
	- *tools* &mdash; [some useful development scripts](/Tools.md)

To run this project from the Ren'Py launcher, you have three options:
1. Change your projects directory in the Ren'Py launcher Preferences to *ProjectTemplate*
1. Move *ProjectName* to your existing Ren'Py projects directory (but don't delete *ProjectTemplate*)
1. (Windows) Add Ren'Py to your PATH variable. Edit `launch.ps1` and `reset.ps1` so "ProjectName" matches whatever you changed the folder name to. Now you can use `launch.bat` and `reset.bat` to run the game and clear persistent data, respectively.

## Editing project script files
The only things you'll need to edit for the most part are some variables. You can find most information about how each variable works through their comments and comment headings.
- `## ---! {Some Heading}` &mdash; blindly deleting the code described below will change the game and/or throw an error.
- `## --- {Some Heading}` &mdash; code below is either commented out or just redeclares a default; you can delete it safely.
- `## {Some comment}` &mdash; more information! wow!
- `#{...}` &mdash; (note no space) commented-out code; remove the pound sign to make this code functional.

Version numbers (e.g. `(6.9.9)`) before variable names show the version of Ren'Py a config variable was added in if I could find it.

>You don't have to edit all variables and there are some you shouldn't touch unless you know what you're doing.

When editing files, you'll sometimes notice a long `#--------{...}` line used to separate code blocks into sections:
- Top section &mdash; contains variables you may want to edit.
- Middle section (if present) &mdash; contains helpful predefined variables you don't *need* to edit but may want to reference in your screens, styles, and code.
- Bottom section &mdash; do not edit unless you know what you're doing! Contains functions and programmatically defined variables (e.g., created using list/dictionary comprehension).

### Variable names/conventions
Screen text, character names, and other string variables may be wrapped in `_()`. That's Python's `gettext` function. Ren'Py uses it to generate translations.

Text outside of story dialogue should use this function to be added to the list of translateable strings.
- Text enclosed in `_()`, with one underscore, is translated when it is shown.
- Text enclosed in `__()`, with two underscores, is translated immediately, making this function suitable for more programmatic usage.

Variable names in all caps are <u>constants</u>: they are never changed after being defined, only used for reference by other stuff.

Variables ending in "\_names" and "\_map" are dictionaries. "\_names" variables will have their order defined by an associated "\_list" variable.

### Init blocks and Python statements
Preference variables must be set using a `default` statement, as this handles setting up  initial preference values in a persistent dictionary.

However, non-preference variables can also be set using a `define` statement, which has the arguable performance benefit of declaring it as a constant. However, I've defined most of them inside init blocks for indentation purposes.

Most of these blocks will run with default priority. Some have an offset specified (e.g. using `init offset = {number}` or `init {number} python:`) for specific reasons that are commented. If you move the code in them to another file, keep that same offset value or Ren'Py will either ignore your code or raise an Exception.

Similarly, `python early:` blocks contain code that needs to run before persistent data is loaded.

### Functions
Functions are documented using numpydoc inline documentation conventions. The ones beginning with an underscore are usually intended to be called by other functions rather than directly.
