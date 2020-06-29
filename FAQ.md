### Will I get banned?

While I can't guarantee anything, I'm willing to say *no*. There are several reasons for this:

- League VCS does not modify any game files whatsoever. You can think of it as a slightly more complicated auto-file-copier. The only actions it performs on your installation are
  1. Read the patch version from `League of Legends.exe`
  2. Copy new files to another folder.
- Riot has put out their stance on third-party applications on [this support page](https://support-leagueoflegends.riotgames.com/hc/en-us/articles/225266848-Third-Party-Applications).

  > No software should interfere directly with the in-game player experience, from when you press “Play” to the end-of-game screen.

  > If it directly impacts gameplay in any way, it’s not acceptable.

  League VCS offers *NO* in-game advantage, so I think we're in the clear.

However, if you're still not convinced, I totally get it.

### Does this make my computer lag?

No. League VCS is particularly designed to be as efficient as possible. In addition, we tell Windows to treat the app with the lowest possible priority (basically, "do everything else, then do this"). I personally have not experienced any dips in FPS or responsiveness of my computer. 

However, if you still experience a dip in performance for whatever reason, you can simply exit League VCS and reopen it once you're done. It will pick up where it left off.

### Does it consume ridiculous amounts of storage space?

Yes and no. Yes, it does preserve every League of Legends version to ever exist, which does take up quite some storage. However, it does this intelligently. It doesn't just copy your entire installation every single patch. That's wasteful, but there really was no alternative if you were copying the folder. This goes through every file and determines whether it already has a copy. A case this might happen is if Wukong gets nerfed, but Cassiopeia remains unchanged. The game files relating to Cassiopeia, therefore, are identical to those from the previous patch.

The app recognizes this and doesn't make a second copy of the same data. You can read more about the [inner workings here](How-It-Works).

### Things broke. What do I do?

The first step would be to [open a new issue on GitHub](https://github.com/preyneyv/league-vcs/issues/new) with information about:

- What you were doing when it broke.
- What exactly "broke".

as well as the log file. You can find the log file under `{League VCS folder}\logs\{date-and-time}.log`. It's probably the most recent logfile that you need.