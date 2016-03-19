# Introduction

This repository contains a sample AutoHotKey (AHK) file. Its only ambition is to provide SAS<sup>&reg;</sup> programmers with a template for creating HotStrings that they can use to make their coding lives simpler. Only about 5 percent of the features of AHK will be presented. Which is a good thing if you're new to the AHK software.

HotStrings are longer versions of HotKeys. In AHK you define a HotString and associate a longer text string with it. Later, when you type the HotString, the AHK software will replace the HotString with the longer text string that you defined earlier. HotString substitution works in text editors (NotePad, UltraEdit, etc.), SAS editors (Enterprise Guide, Enhanced Editor in PC SAS, etc.), word processors (MS Word, Libre Office Writer, etc.), web browsers, etc.

# Example HotStrings

As a specific example, we might choose to define the HotString `imho` and associate with that the longer text `in my humble opinion`. The AHK syntax for this is relatively straightforward.

`::imho::in my humble opinion`

To pick something a little more SAS-like, we might associate the HotString `commblock` with the shell of a comment.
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
I personally find that I am much more likely to comment my code appropriately when I have the HotString `commblock` available to me in my editor.

# Basic AHK Options

To create your first .ahk file simply right-click in Windows Explorer and select New -> AutoHotKey Script. Open the resulting .ahk file using any ole text editor. You will see that 4 lines worth of options have been pre-specified. Keep these as they are.

You might choose to seed your .ahk file with the `imho` and `commblock` examples mentioned above.

Having created a couple of basic HotStrings, the first additional option worth adding to your .ahk file is the following:
```
#Hotstring EndChars `n`t
```
The effect of this option is to restrict when HotString resolutions occur. This line only allows HotStrings to resolve if either Tab or Enter is pressed immediately after the HotString is typed. With this option in effect, if any other keystroke follows the HotString, said HotString will not resolve to the long text.

In order to be able to use the .ahk script that you have created, right-click on the .ahk file in Windows Explorer and select **Run Script**. Each time you edit your .ahk script you will need to select Run Script again in order to launch the new version. In order to immediately launch the revised script without the default "are you sure" pop-up, add the following option to your script:
```
#SingleInstance force
```
Lastly, in AHK you begin your comments with a semicolon.
```
; This is a comment in AHK.
```