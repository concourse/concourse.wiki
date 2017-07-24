# Install the OS

## For Toronto

1. Reboot the machine and hold Alt/Option
1. Select the network boot option "10.12.3" (or whatever is the highest - they reflect the OS X version)
1. Once booted, select the "Floater" option and press "Play".
1. At this point you can just wait for the machine to reboot into the new image. No need to babysit.

# Bootstrap

1. Log in with the default workstation password (ask someone around you or ask IT)
1. Clear out the default apps (we'll be cask-installing some of them later).
  
   Run the following **with Terminal.app**, as we'll be removing iTerm.

   ```bash
   rm -rf /Applications/Google\ Chrome.app
   rm -rf /Applications/Android\ Studio.app
   rm -rf /Applications/IntelliJ\ IDEA.app
   rm -rf /Applications/iTerm.app
   ```
   
   Clear the junk out of the Dock, too.
 
1. Bootstrap the machine by running the following:
  
   ```bash
   git clone https://github.com/vito/dotfiles ~/dotfiles
   ~/dotfiles/osx-bootstrap
   ```

# Tweak

1. Start ShiftIt, and configure it to start automatically. It'll prompt to open System Preferences to change Accessibility settings, but it'll take you to the wrong place, because reasons. Go back and then go to `Security & Privacy > Privacy > Accessibility` and check the box next to ShiftIt. Then start ShiftIt again.
1. Start iTerm and change the color palette to Pastel, so the blues are more readable.

# Done!

You can now start using iTerm and adding things to the Dock.

The `vim` config is in [vito/dot-nvim](https://github.com/vito/dot-nvim). Please don't change it willy-nilly; it tries to be fast an unassuming, so if there's some default you don't like or want to change, please open an issue/PR.