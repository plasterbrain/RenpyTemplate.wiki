# Third-Party Licenses
(All of this comes with the prerequisite IANAL disclaimer, of course. We love that shit here on Github. Not being a lawyer is every programmer's second favorite activity.)

The Ren'Py engine, as well as Python, the language it uses, are open source clusterbombs, built on oodles of software that is free to use, distribute, and modify, but which requires a cumulative series of attributions under a variety of licenses. Due to a combination of factors including, I assume, Python's interpretive nature, LGPL requirements, and personal ethos, the source code for most of these dependencies is included with your distribution build, which means you are on the hook for attributing them properly.

To solve this dilemma, when you create a Ren'Py project from the launcher itself, an in-game "About" screen is generated that links to Ren'Py's online documentation page on third-party licenses. The Ren'Py folder included in your game distribution also comes with its own verbose license file, as well as the appropriate license files for DejaVu Sans and OpenDyslexic fonts.

This page will describe the way license attributions are handled in the project template as well as legal considerations if you want to roll your own manual and/or "About" screen.

## What's in the copyright section
In this project template, I have removed the in-game about screen and instead included a wealth of license information in the manual file, where I believe it is best suited. :)

The game manual includes all the copyright notices you likely need for a default distribution of Ren'Py-built software. The copyright names and years found therein correspond to the dependency versions listed at [renpy-deps/source](https://github.com/renpy/renpy-deps/tree/9624732daacd7cada869e7fda8488d14471f2b38/source).

The wording under these notices lists various licenses as "the [library name] license," rather than the name of the generic license. This is in the interest of making the guide accessible to screenreader users who may choose to pull a list of all document links without context.

Based on my research (read "fierce Googling"), I've also corrected what I believe to be outdated or inaccurate parts of Ren'Py's online license page:
- FreeType is listed as being under the FTL rather than zlib.
- libjpeg-turbo is under the BSD-3, zlib, and IJG licenses, rather than the LGPL
- py2exe is not mentioned since I don't think it's distributed with built games.
- pyobjc is not mentioned since I can't find any modern reference to it from a cursory search in the repositories.
- Similarly I don't see SDL_TTF in the current Ren'Py build dependencies folder.

## Instructions for including license info in your manual
### Required steps
1. Remember to add the appropriate info for any third-party Python modules you've added (such as Discord RPC) to the game, if any. If you need to reference a license that's not included in under *help/licenses*, make a copy of *help/licenses/template.html* and use it to create your own license page. Yeah, you have to format everything manually. Now you know how it feels to be me for a day.
1. Update the font copyrights to reflect any fonts you added or removed. Most embeddable fonts will be licensed under SIL-OFL.
1. Remove the section on the Steamworks API at the bottom if you're not releasing on Steam.
1. Remove the section on zSync if you're not using the web updater feature.
1. Your EULA, if you have one, cannot forbid reverse-engineering of any LGPL-licensed dependencies (FFMpeg, FriBidi, and Pygame).

Various dependency licenses included with Ren'Py require attribution in your "documentation." Whether "documentation" for your game refers to Ren'Py's online documentation or your own game manual is up to you and your non-existent team of indie game lawyers to decide.

I will nonetheless include here, for your reference, a list of the required attributions, which are included in the template manual already, but may be pertinent if you decide to create your own manual or not use one at all.

1. Due to libjpeg-turbo's reliance on Independent JPEG Group software, "accompanying documentation" should include the text, "This software is based in part on the work of the Independent JPEG Group." And why shouldn't it? We're all grateful for JPEGs.
1. BSD 3-licensed libraries (ANGLE, GLEW, and libjpeg-turbo) need their associated copyright notice, as well as the license text, in "the documentation and/or other materials provided with the distribution."
1. FreeType requires acknowledgement "somewhere in your documentation." Their recommended format is, "Portions of this software are copyright © 2002-2019 The FreeType Project (www.freetype.org). All rights reserved."
1. Python's license wording suggests the copyright notice/license text should be "retained" when distributing Python or a modified version of Python, and not much else. However, the [license FAQ](https://wiki.python.org/moin/PythonSoftwareFoundationLicenseFaq#Can_I_bundle_Python_with_my_non-open-source_application.3F) explains you should exlicitly include a copy of the license (including the historical Python "license stack"). The license requests the notice, "Copyright (c) 2001, 2002, 2003, 2004, 2005, 2006 Python Software Foundation; All Rights Reserved," as well as a mention Python's registered trademark status, as recommended by the FAQ.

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

#### What if I don't want to include a game manual?
If you are using libraries and assets, such as fonts, that are not distributed with Ren'Py by default, you will need to find another way to attribute them, if necessary, such as by including the appropriate license files in your game folder.

For dependencies and fonts included with Ren'Py by default, you should be safe relying solely on Ren'Py's included LICENSE file. This file includes various attributions, full text of generic licenses, and links to the engine's various online repos for broad LGPL-compliance.

## Instructions for including license info in your "About" screen
### Required steps
1. The LGPL states "if [your] work during execution displays copyright notices, you must include the copyright notice for the [LGPL libraries] among them, as well as a reference directing the user to the copy of [the LGPL]." Keep that in mind if you include copyright info in an about screen or as part of the credits in your actual game. (FriBidi, FFmpeg, and Pygame are the dependencies licensed under LGPL.)

## Instructions for including license info in your project files/folders
### Required steps
1. If you use Ren'Py (*.rpy*) scripts made by other users in your game, check to ensure you are complying with license requirements. Most are MIT-licensed. If you are building your game with only *.rpyc* files available and/or the licenses explicitly request attribution, you should probably mention these extensions in your documentation. If your uncompiiled *.rpy* files are part of the distributed game, including the license text and copyright notice at the top of the file(s) is probably sufficient.

~~This is me with my IANAL hat on, but MIT is the "I don't really care, just pick something" of licenses for indie open source developers, meaning nobody's going to come after you if you do this incorrectly. Casually ignoring or abbreviating the attribution requirement is pretty common juuuust saying~~

### Maybe required steps
1. It's generally believed that iOS app store DRM requirements are incompatible with LGPL software, as the point of the license is to let end users compile their own versions of the LGPL library. [Pytom explains his approach to this problem here](https://github.com/renpy/pygame_sdl2/issues/109#issuecomment-412156973). If you manage to get a project working on iPhones, ensure your distribution is LGPL-compliant to the best of your ability.