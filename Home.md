# Introduction

This repository contains a very simple [sample](https://github.com/srosanba/sas-autohotkey/blob/master/New%20AutoHotkey%20Script.ahk) AutoHotKey (AHK) file. Its only ambition is to provide SAS<sup>&reg;</sup> programmers with a template for creating Hotstrings that they can use to make their coding lives simpler. Only about 5 percent of the features of AHK will be presented. Which is a good thing if you're new to the AHK software.

Hotstrings are longer versions of Hotkeys. In AHK you define a Hotstring and associate a longer text string with it. Later, when you type the Hotstring, the AHK software will replace the Hotstring with the longer text string that you defined earlier. Hotstring substitution works in text editors (NotePad, UltraEdit, etc.), SAS editors (Enterprise Guide, Enhanced Editor in PC SAS, etc.), word processors (MS Word, Libre Office Writer, etc.), web browsers, etc.

# Example Hotstrings

As a specific example, we might choose to define the Hotstring `imho` and associate with that the longer text `in my humble opinion`. The AHK syntax for this is relatively straightforward.

`::imho::in my humble opinion`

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
I personally find that I am much more likely to comment my code appropriately when I have the Hotstring `commblock` available to me in my editor.

# Creating Your First .ahk File

To create your first .ahk file simply right-click in Windows Explorer and select New -> AutoHotKey Script. Open the resulting .ahk file using any ole text editor. You will see that 4 lines worth of options have been pre-specified. Keep these as they are.

You might choose to seed your .ahk file with the `imho` and `commblock` examples mentioned above.

# Hotstring Resolution

Having created a couple of basic Hotstrings, the first additional option worth adding to your .ahk file is the following:
```
#Hotstring EndChars `n`t
```
By default Hotstrings resolve when the first post-Hotstring keystroke is any of the following: ```-()[]{}:;'"/\,.?!`n `t``` The effect of the above Hotstring EndChars option is to restrict when Hotstring resolutions occur. Specifically, this line only allows Hotstrings to resolve if either they Tab or Enter key is pressed immediately after the Hotstring is typed. 

# Launching Scripts

In order to be able to use the .ahk script that you have created, right-click on the .ahk file in Windows Explorer and select **Run Script**. Each time you edit your .ahk script you will need to select Run Script again in order to launch the new version. In order to immediately launch the revised script without the default "are you sure" pop-up, add the following option to your script:
```
#SingleInstance force
```

# Comments in AHK

Lastly, in AHK you begin your comments with a semicolon.
```
; This is a comment in AHK.
```