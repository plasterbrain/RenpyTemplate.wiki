# Building game editions, episodes, or DLC
AFAIK Steam is the only platform with proper DLC support. So if you have, like, an Itch-exclusive game, you may want to reconsider your DLC or episodic release plans.

## Step 1. Files & packages
One way of handling DLC is as follows:
1. Put all your DLC content in one or more subfolders, or otherwise organize it in some way that makes it easy to target all the DLC content at once with a glob pattern.
1. Ensure the DLC files are included in your build configuration.
1. Build your game.
1. Configure the command line tools (as shown later on) to exclude the DLC subfolder(s)/files from your main game package.
1. (Steam) Configure a depot for the DLC that points to the DLC subfolder(s).

If you want to avoid having to rebuild the entire game every time you update DLC, you can create a separate DLC list and package:
1. Classify DLC-exclusive files to a list (like "bonus_files")
1. Create a package for your DLC:
	```python
	build.package("dlc", "", "bonus_files", "DLC Episode", dlc=True)
	```
	Parameters are as follows:
	1. Code-friendly name for this package.
	1. Package format, which should be left blank for DLC.
	1. A string of all file lists to be included in this DLC package, separated by space.


# Mobile
## Distributing to the Google Play Store
To add Google Play in-app purchases or if the size of your build exceeds 100MB, you'll need a [Google Play publisher account](https://support.google.com/googleplay/android-developer/answer/6112435). Registration is $25, and you must be at least 18 years old.
