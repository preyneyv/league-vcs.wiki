## Instructions

1. Head over to the [Releases](https://github.com/preyneyv/league-vcs/releases) page and grab the latest ZIP archive.
2. Extract it anywhere you'll remember (I recommend something like `C:\Users\preyneyv\League VCS`).
3. Launch `League VCS.exe` and complete the configuration.

   [[https://github.com/preyneyv/league-vcs/blob/master/images/initial-config.png|alt=Initial config screenshot]]

   - *Where is your game installation?*  
     This path is where the application will occasionally check for game updates. The path is normally `C:\Riot Games\League of Legends\Game\League of Legends.exe`, unless you changed that when you installed League.

   - *Where do you want to keep old game versions?*  
     We need a folder where all game files (old and new) will be stored. **Make sure this is on a large drive**, since it fills up pretty quickly.
4. *(Optional)* Associate League VCS with your *.rofl files.
   > 1. Use the Open With command.
   > 2. In File Explorer, right-click on a file whose default program you want to change. Select Open With > Choose Another App.
   > 3. Check the box that says “Always use this app to open .[file extension] files.” If the program you want to use is displayed, select it and click OK.
   > 4. If the program isn’t listed, scroll down and click on More Apps. If it *still* isn’t listed, scroll down and click on “Look for another app on this PC”.
   > 5. That will open a dialog box that will let you drill down to find the .exe file for the application you want to make the default.
   
   *From https://techforluddites.com/windows-10-change-the-default-programs-for-opening-files/*

That's all our setup completed!

# Usage

The application will auto-start whenever you log in and sit in your System Tray in the bottom right.

## Watch Replay

There are a few ways to do this.
- Click the system tray icon and a file-picker will open to let you select your replay.
- Right-click the system tray icon and click "Watch Replay".
- If you completed step 4 above, double-click your replay file.

## Scan for Patches

The application will automatically scan for new patches once at startup, and once every hour from then. However, if you want to manually start a search,
- Right-click the system tray icon.
- Click "Scan Now".
*Note*: You cannot start a new scan while one is already in progress.

## Patch List

You can pull up the list of saved patches, and even delete or export them.

- Right-click the system tray icon.
- Click "Settings".
- In the popup window, select the "Patches" tab.

[[https://github.com/preyneyv/league-vcs/blob/master/images/patch-list.png|alt=Patch List screenshot]]

# Advanced Usage

## Game Path List

**WARNING:** Multiple game paths is relatively untested.

Game paths are the game executables that we watch for new patches in. In this app, you can add multiple game paths (if you have multiple game installations, for instance). Most users will not need this feature since, even if you have an NA client and an EUW client, they'll stay relatively in-sync, give or take a few hours.

- Right-click the system tray icon.
- Click "Settings".
- In the popup window, select the "Game Paths" tab.

[[https://github.com/preyneyv/league-vcs/blob/master/images/game-path-list.png|alt=Game Path List screenshot]]