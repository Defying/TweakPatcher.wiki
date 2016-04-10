If you're having issues with running the patcher, check `tweakpatcher.log` (in the same directory as the patcher script). Check the last few lines of output.

###cURL is missing HTTPS support
Solution:

1. [Download & Install MacPorts for your OS X version](https://www.macports.org/install.php)
1. Run `sudo port install curl +ssl` in Terminal
1. Try running `tweakpatcher.sh` again.

###Failed to sign Snapchat.app with entitlements.xml

Solution:

1. Open "Keychain Access" on your Mac
1. Select "My Certificates" under "Category"
1. Delete any certificates beginning with "iPhone Developer"
1. Make a new project in Xcode
1. Press "Fix Issue". It will regenerate a new certificate.
1. Restart Xcode (or your Mac)
1. Try running the patcher again.


###Failed to install <_ipa_> to iOS device
#####Error 0xe8008015: A valid provisioning profile for this executable was not found.

Solution:

1. Open the Xcode project you created earlier
1. Select your iOS device in the top left
1. Make sure the "Deployment Target" is set to your iOS version
1. Press ⌘R
1. Press "Fix Issue" if it asks

If the app shows up on your iOS device, try running the patcher again with the same provisioning profile. 

Example:

`./tweakpatcher.sh patch snapplus Snapchat.ipa com.toyopagroup.picaboo-XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX` (replace the X's with the UUID that was previously generated)


###Snapchat crashes on launch. 
Check the crash log. `Settings -> Privacy -> Diagnostics & Usage -> Diagnostic & Usage Data`

#####The "Dyld Error Message" contains "mmap() errno=1"

Solution:

1. Uninstall the broken Snapchat from your iOS device
1. Open "Keychain Access" on your Mac
1. Select "My Certificates" under "Category"
1. Delete any certificates beginning with "iPhone Developer"
1. Make a new project in Xcode
1. Press "Fix Issue". It will regenerate a new certificate.
1. Restart Xcode (or your Mac)
1. Try running the patcher again.

###

#If your error is not listed, or one of the solutions didn't work, [please make a GitHub Issue.](https://github.com/Defying/TweakPatcher/issues)