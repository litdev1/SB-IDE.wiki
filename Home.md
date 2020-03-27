This is a Small Basic development environment (IDE) with debugger, flow chart visualisation, shapes and controls editor, extension management, extended editing as well as all of the features present in the standard Small Basic IDE.

It should work with any installed version of Small Basic (_C:\Program Files (x86)\Microsoft\Small Basic_ or _C:\Program Files\Microsoft\Small Basic_).  The debugging functions do require Small Basic version 1.1 or later since it uses .Net 4.5 features present in this version onwards.

Feedback welcome...

See the main [Small Basic forum thread for SB-Prime](https://social.msdn.microsoft.com/Forums/en-US/05f9c212-fa4d-4ae2-b4f0-11e8039c49af/new-sbide?forum=smallbasic) for additional questions/requests/bugs etc.

# Installation
1] Download and save the zip somewhere

2] Unblock the downloaded zip file (this allows the unzipped exe and dlls to be used)

3] Locate the downloaded zip in File Explorer, then right click Properties->General->Unblock

3] Unzip the contents of the zip somewhere, maybe an empty folder in Documents or in the SB installation folder (not the lib folder)

4] Run SB-Prime.exe 
 
# Documentation
A short guide to debugging with SB-Prime ([How to Debug](http://litdev.co.uk/forum/HowToDebug.pdf)).

# Plugins
Plugins may be written for SB-Prime.  A sample VS 2017 project to get you started may be downloaded from [litdev.co.uk/downloads/SBSamplePlugin.zip](http://litdev.co.uk/downloads/SBSamplePlugin.zip).

A GitHub version of the plugin sample source code is also available from [https://github.com/litdev1/SBSamplePlugin](https://github.com/litdev1/SBSamplePlugin).

Plugin dlls should be unblocked if downloaded, then placed in a subfolder of the SB-Prime.exe location, called 'plugins'.

Using the plugin sample, only the _SBSamplePlugin.dll_ file should be placed in the plugins folder.

The dlls in the plugins folder will be auto detected and loaded to a new ribbon button if they are are correctly created.