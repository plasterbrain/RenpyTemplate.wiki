# Third-Party Licenses
<span style="font-size:5rem;"><em>(I am not a lawyer)</em></span>

<a target="_blank" href="https://icons8.com/icon/Gc75lTR6pLYi/flower-doodle">Flower Doodle icon by Icons8</a>

Like many fine pieces of software, Ren'Py depends on all sorts of open source libraries and extensions that are free to use, distribute, and modify, but which have certain stipulations for their use, including a link to source code and/or a cumulative series of attributions in some cases.

This page describes the way license attributions are handled in the project template, as well as legal considerations if you want to roll your own manual and/or "About" screen.

## How licenses are handled

Ren'Py attempts to address the myriad dependency license requirements:
1. Firstly by including the appropriate OFL license text files under *renpy/common* as well as *renpy/LICENSE.txt*, which briefly lists the program's dependencies, includes the full text of relevant licenses, and links to the engine's source code in all its formson Github.
1. Secondly by including an in-game "About" screen, which links to Ren'Py's online documentation page on third-party licenses, in projects generated in the launcher from the engine boilerplate.

This project template does NOT include an in-game about screen, instead offering more verbose, offline license information in the manual.

The wording under these notices lists various licenses as "the [library name] license," rather than the name of the generic license. This is in the interest of making the guide accessible to screenreader users who may choose to pull a list of all document links without context.

Based on my research (read fierce googling), I've also corrected what I believe to be outdated or inaccurate parts of Ren'Py's online license page:
- FreeType is listed as being under the FTL rather than zlib.
- libjpeg-turbo is under the BSD-3, zlib, and IJG licenses, rather than the LGPL
- py2exe is not mentioned since I don't think it's distributed with built games.
- pyobjc is not mentioned since I can't find any modern reference to it from a cursory search in the repositories.
- Similarly I don't see SDL_TTF in the current Ren'Py build dependencies folder.

It's generally believed that iOS app store DRM requirements are incompatible with LGPL software, as the point of the license is to let end users compile their own versions of the LGPL library. [Pytom explains his approach to this problem here](https://github.com/renpy/pygame_sdl2/issues/109#issuecomment-412156973).

## Instructions for compliance
### Maybe required steps
1. If you are including the manual as-is:
	- Remove the Steamworks API notice if you're not distributing on Steam
	- Remove the Lato notice if you are not using/distributing the Lato font (it's included in the template to match itch.io's typography for the itch.io update checker).
1. If you are rolling your own manual, the following requirements may be pertinent depending on whether you classify the manual (as opposed to Ren'Py's manual and license file) the "documentation" for your game:
	- BSD 3-licensed libraries (ANGLE, GLEW, and libjpeg-turbo) need their associated copyright notice, as well as the license text, in "the documentation and/or other materials provided with the distribution."
	- Due to libjpeg-turbo's reliance on Independent JPEG Group software, "accompanying documentation" should include ```This software is based in part on the work of the Independent JPEG Group.```
	- FreeType requires acknowledgement "somewhere in your documentation." Their recommended format is, ```Portions of this software are copyright © 2002-2019 The FreeType Project (www.freetype.org). All rights reserved.```
1. If you are including an about screen or other in-game copyright notices:
	1. You must include the copyright notice for LGPL-licensed dependencies (FriBidi, FFmpeg, and Pygame), as well as a reference directing the user to a copy of the license (you can use the HTML one in the manual folder or just refer to Ren'Py's *LICENSE.txt*).
1. The following notices are included in the template manual already. However, if you are not using the manual's license section, they are required in either your game's documentation OR the about screen (or both!):
	- Copyright notices in Apache-licensed libraries (Requests)
	- Python's [license FAQ](https://wiki.python.org/moin/PythonSoftwareFoundationLicenseFaq#If_I_bundle_Python_with_my_application.2C_what_do_I_need_to_include_in_my_software_and.2For_printed_documentation.3F) says "You should include the notice, ```"Python" is a registered trademark of the Python Software Foundation```."
1. The following notices are included in the template manual already. However, if you are not using the manual's license section, they are required in either your game's documentation, the about screen, OR somewhere in your game folder or distributed source files (*.rpy*) where they can be accessed by users:
	- If you're keeping Lato (bundled with this template), you should include its copyright notice and a copy of the SIL-OFL 1.1 somewhere (such as a text file). If you're not using Lato in your project, delete the font.
	- You should include attributions and licenses, if applicable, for any third-party modules (such as Discord RPC), Ren'Py scripts, fonts, CC-licensed assets, etc., that you add to your game.
		- If you need to reference a license that's not included in under *help/licenses*, make a copy of *help/licenses/template.html* and use it to create your own license page. Yeah, you have to format everything manually. Now you know how it feels to be me for a day.
		- Many 3rd-party Ren'Py scripts are MIT-licensed, and include the attribution notices in the file heading, meaning you don't need an additional notice if you're distributing the uncompiled *rpy* scripts with your game.
	- MPL-licensed libraries (Certifi) require you "inform recipients of the Executable Form how they can obtain a copy of [the] Source Code Form." AFAIK only the compiled (*.pyo*) code for Certifi is bundled with Ren'Py game distributions, so I would include reference to Certifi's source code if possible for the sake of completeness.
1. In your EULA, if you have one, and the licensing terms for your game code, if applicable:
	 - You cannot forbid the reverse-engineering of any LGPL-licensed dependencies (FFMpeg, FriBidi, and Pygame).
	 - You cannot limit the rights granted by the Mozilla Public License 2.0 re: any MPL-licensed dependencies (Certifi), such as access to its source code.
1. If you have been modifying or deleting the license files included with Ren'Py, either manually or with some CI/CD process, STOP.

### Optional steps
Ren'Py, and therefore this project, operate on the assumption that linking to an online version of the source code for LGPL-licensed components fulfills the license's requirements.
1. For better compliance, you should update the Pygame_sdl2 link in the template's manual to link against a specific release version [specific release version](https://github.com/renpy/pygame_sdl2/releases) based on which version of Ren'Py you're using.
1. If you want, you can include a written offer to send anyone who requests it a copy of the LGPL source code, valid for three years, which you will totally and definitely follow up on. You are allowed to charge money to cover the costs of distribution if you're sending it as a CD and such. That's kind of fun, and there's no clause against responding to anyone who asks for this service with "Are you kidding me?"

### Things you can safely remove
- (*gpl2.html*) Entire file if you haven't included any GPL-licensed libraries in your game.
- (*cc3-human.html*, *iconmonstr.html*, *pixabay.html*, *unlicense.html*) Entire files if you don't want them. These are included for convenience but are not necessary even if you use assets under their licenses.
- (*cc3.html*, *cc4.html*) Entire files if you did not use any resources under Creative Commons 3.0 or 4.0, respectively.
- (*artistic2.html*) Entire file if you are not using the web updater and have not included anything else using this license.
- (*ftl.html*) Entire file. Including the FreeType License itself is not a requirement when distributing the binaries.
	- (*help.html*) Remember to remove the link to the Freetype License if you removed the file.
- (*bzip2.html*, *libpng.html*, *zlib.html*) Entire file. Zlib-licensed libraries (including bzip2 and libpng) don't actually require attribution or license info.
	- (*help.html*) Remove copyright notices of zlib-licensed software if you're so inclined.

You do not have to include the *LICENSE* or *LICENSE-3RD-PARTY* files from this template in your distributed game if you've attributed Lato correctly and left the MIT notices in the various CSS/JS files in-tact.