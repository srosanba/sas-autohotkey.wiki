# Introduction

Hotstrings are longer versions of Hotkeys. In AutoHotKey (AHK) you define a Hotstring and associate a longer text string with it. Later, when you type the Hotstring, the AHK software will replace the Hotstring with the longer text string. Hotstring resolution works in text editors (NotePad, UltraEdit, etc.), SAS<sup>&reg;</sup> editors (Enterprise Guide, Enhanced Editor in PC SAS, etc.), word processors (MS Word, Libre Office Writer, etc.), web browsers, etc.

This repository contains a very simple [sample AHK file](https://github.com/srosanba/sas-autohotkey/blob/master/New%20AutoHotkey%20Script.ahk). The only ambition of the sample is to provide SAS programmers with a template for creating their own set of Hotstrings. Only about 5 percent of the features of the AHK software will be presented. Which is a good thing if you're new to the AHK software.

# Installing AHK

Download AHK at [autohotkey.com](https://autohotkey.com/) using the Download link on the right side of the page. Choose Exit once the installer completes.

# Creating Your First .ahk File

To create your first .ahk file simply right-click anywhere on the Windows desktop and select **New** -> **AutoHotKey Script**. Open the resulting .ahk file using any ole text editor. You will see that several lines worth of options and comments have been pre-specified. Keep these as they are.

# Creating Your First Hotstring

We might choose to define the Hotstring `imho` and associate with that the longer text `in my humble opinion`. The AHK syntax for this is relatively straightforward.

`::imho::in my humble opinion`

Once you have added this line of code to your .ahk file, save the file.
# Launching Scripts

In order to be able to use the .ahk script that you have created, right-click on the .ahk file and select **Run Script**. 

# Using Your First Hotstring

Open a new window in your text editor. Type `imho` and then press the Enter key. Watch the text-substitution magic happen!

# Creating Your Second Hotstring

To pick something a little more SAS-like, we might associate the Hotstring `commblock` with the outline of a multi-line comment.
```
*--------------------------------------------------;
*---------- ----------;
*--------------------------------------------------;
```
The AHK syntax for multi-line text substitution requires the addition of parens around the longer text.
```
::commblock::
(
*--------------------------------------------------;
*---------- ----------;
*--------------------------------------------------;
)
```

Each time you edit your .ahk script you will need to save and select Run Script again in order to launch the new version. In order to immediately launch the revised script without the default "are you sure" pop-up, add the following option to your script:
```
#SingleInstance force
```

# Comments in AHK

In AHK you begin your comments with a semicolon.
```
; This is a comment in AHK.
```
Just like in SAS, it is a good idea to comment your AHK scripts.

# Hotstring Resolution

By default Hotstrings resolve when the first post-Hotstring keystroke is any of the following: ```-()[]{}:;'"/\,.?!`n `t``` Some programmers prefer to limit the set of post-Hotstring resolution keystrokes by adding the following option to the .ahk file:
```
#Hotstring EndChars `n`t
```
This option only allows Hotstrings to resolve if the first post-Hotstring keystroke is either the Tab or Enter key. Adding this option to your script is... wait for it... optional.

# Add to Startup

In order to avoid having to manually launch your AHK script each time you reboot your computer, add a shortcut for the .ahk file to your startup folder. In Windows 7 the startup folder is `C:\Users\<user name>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`.