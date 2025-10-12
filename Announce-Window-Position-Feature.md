# Announce Window Position
Author: Kieran Gilpin<br>
Link to Add-on Repo: [Here](https://github.com/ktg010/NVDA-Addons/tree/Kieran's-Addon)
## Description
Referenced Issue: [Here](https://github.com/nvaccess/nvda/issues/17842)<br>
* This feature relays the position of a minimized window relative to the screen when moving the window via keyboard shortcuts (alt+space, m, arrow keys). The purpose of this is to give users a general idea of their position on the screen. Currently, NVDA relays no feedback to the user when such actions are performed. This can be problematic if a window is mistakenly moved off screen and is unable to be located by the user.
## General Approach
* This feature is structured as an add-on. It is packaged separately and adds the feature to the existing source code of the build it was downloaded from, rather than modifying source code directly. This add-on is a global plugin, as the feature must work across a variety of applications. For more information on the distinction between global plugins, and add-ons that only affect single applications, see the [Add-on Dev Guide](https://github.com/nvdaaddons/DevGuide/wiki/NVDA-Add-on-Development-Guide).
* To do this, it was required to bind the aforementioned keyboard shortcuts to scripts that only fire if the proper conditions are met (mainly, a window is the object of focus). As the alt+space command is not utilized by any other facet of NVDA, and has only recently been repurposed as a co-pilot shortcut (can be disabled in Windows settings), the native functions of the window movement are not impacted.
## What Went Right
* 
## What Went Wrong
* 