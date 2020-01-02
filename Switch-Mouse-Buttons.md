If you are a Windows user and like switching back and forth between left- and right-handed setups, here's a trick for you. Following these setup instructions will let you switch the primary mouse button with a simple press of `Windows+a`.

# Instructions

Begin by creating a shortcut that opens the mouse controls. 
- In a convenient folder, right-click and select New -> Shortcut. 
- Paste the following string into the location field: `%SystemRoot%\System32\rundll32.exe shell32.dll,Control_RunDLL main.cpl,,0`
- Click `[Next]` and name the shortcut as “mouse” with no file extension.
- Double-click on the shortcut to verify that it does indeed open your mouse controls.
- Close the mouse controls.

Next, add the following to your existing AutoHotKey script:

```
;--- toggle primary mouse button with Windows+a ---
#a::
   Run, "_mouse_path_here_"
   sleep 250
   send {Space}
   Send {Enter}
Return
```

To obtain the mouse path, shift+right-click on the mouse shortcut and choose Copy as Path. My mouse shortcut file lives under H:\AutoHotKey, so my mouse path is “H:\AutoHotKey\mouse.lnk”. Your mouse path may be different.

Final steps:
- Save your AHK file.
- Right-click on your AHK file to Run Script.
- Press Windows+a.  
  - You should see the mouse controls appear briefly. Once the controls disappear, your primary mouse key should be different.
  - Press Windows+a again to return controls back to the previous state.

# Potential Laptop Gotcha

If you have a laptop with a touchpad, the mouse shortcut might not open on the Buttons tab, in which case you might need to add a Ctrl+Tab command (or two) in order to end up on the correct tab of the mouse controls. Do this by adding a line under `sleep 250` that reads `Send ^{Tab}`. 
