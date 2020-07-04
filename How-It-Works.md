_Note: This page will talk in detail about the inner workings of League VCS. This is not necessary knowledge to use the application._

League VCS can be considered to be two parts: the game-specific logic (that handles replays, auto-storing new versions, 
and all the other features you see) and the repository (that version-controls the game files).


## The Game-Specific Logic
This is the part that handles everything specific to League of Legends, like launching replays and auto-storing new versions.

### Auto-Store Versions
League VCS auto-starts on login and sits in your system tray throughout your computer's uptime. Every hour, it does the following for each registered game directory:

- Find `League of Legends.exe`
- Read the version string from the game executable's metadata. ([game.py, L23-26](https://github.com/preyneyv/league-vcs/blob/master/league_vcs/parsers/game.py#L23-L26))  
  (You can read this too, under `Right-click` > `Properties` > `Details` > `File version`)
- Check if the version already exists in our list of stored versions.
  - If yes, do nothing.
  - If no, ask the repository to add the new game version. ([More on this below](#Adding-a-Patch).)

### Launch Replays
When you launch a replay, League VCS needs to determine the patch that the replay came from, then launch the corresponding executable from the repository.
- Read the game version from the `.rofl` file. ([rofl.py, L22-24](https://github.com/preyneyv/league-vcs/blob/master/league_vcs/parsers/rofl.py#L22-L24))
- Check if we have the required game version in our repository.
  - If yes,
    - Ask the repository to restore that version.
    - Launch the replay with the restored game version.
  - If no, tell the user and exit.


## The Repository
This is the part that stores old game versions on your filesystem. League VCS uses an entirely custom version-control system written specifically for the purpose of storing large files.

Naturally, I can't naively store all the files every patch, since a League of Legends installation is HUGE (about 8GB). Storing each file every patch becomes 8GB per patch, which is extremely expensive (storage-wise) for your average Joe. I explored using something like Git to preserve old League versions, but it didn't work too well, since Git is primarily designed as a text-file version control system, and it took really long to add a patch to its index, even with an extension like Git LFS. I decided to write my own.

### The Approach
Ideally, I'd only like to store the files that change between patches, as opposed to storing every file every patch. That way, I can benefit from the fact that not all game files change in every patch. For instance, if Wukong gets nerfed, but LeBlanc doesn't get changed at all, there's no real reason to store LeBlanc's game files again.

Now I have the problem of having to figure out if two files are the same.

The direct way is to compare the two files' contents (load both of them into memory and compare their values). This works great for small files, but for files in the order of tens of MB, it's extremely expensive in terms of RAM and time, since you need to compare every single bit. There is some optimization you could potentially do, but you'll still end up with a sub-par solution. Instead, the way I chose to detect this is through a cryptographic hash function (specifically, SHA-256). You can read more about them [here](https://en.wikipedia.org/wiki/Cryptographic_hash_function), but the gist of it is this:

- Given an arbitrary-length input (called message), you'll get a fixed-length output (called digest). 
- The same input will always give the same output.
- Even slightly-varying inputs will give widely different outputs.

SHA-256 produces a 32-byte (or 256-bit, hence the name) output.

### Adding a Patch
- For every file in the target folder, calculate its SHA-256 hash.
- For each hash, check if a file exists with the name `<repo-dir>/lvcs/files/<hash>`
  - If yes, the we already have the file. Skip it.
  - If no, it's a new file.
    - Write its contents to `<repo-dir>/lvcs/files/<hash>`.
    - Mark it as read-only.
  
  (By storing each file with the name as the hash of its contents, we can guarantee that we don't have duplicates, regardless of where its from.)
- After copying every file, create a new file under `<repo-dir>/lvcs/patches/<patch-name>.json` that has a mapping of every required hash to the relative folder it exists in. 
  ```json
  {
    "<hash>": [
      "target\\file\\path.exe",
      "another\\file\\path\\if\\we\\need\\two\\copies.wad"
    ],
    "d86fb63d36616cab6ba7f2b1913a97cdb026f4e23ba50015b1606f93ee21f1e7": [
      "BsSndRpt.exe"
    ],
    "2386db75f20f6a402b344b3d73b21f7ce7ca7ccb5fae76dbeb71ac3483208db5": [
      "DATA\\FINAL\\Champions\\Aatrox.en_US.wad.client"
    ]
  }
  ```
  You can see the full patch file for `10.13.326.4870` [here](https://github.com/preyneyv/league-vcs/blob/master/images/10.13.326.4870.json).

### Restoring a Patch
Now we have a folder full of hash files, but they're pretty useless in their current state. That's where the patch file comes in.
- Check if `<repo-dir>/lvcs/patches/<desired-patch>.json` exists.
  - If no, exit with failure.
- Read the patch JSON file.
- For every entry,
  - Make a hard-link from `<repo-dir>/lvcs/files/<entry-hash>` to `<repo-dir>/current/<entry-path>`.  
    I use a hard-link instead of copying since it's faster and doesn't use any more storage space.

### Deleting a Patch
Deleting the patch is easy. Deleting its linked files, however, uses basic set theory. Who knew 10th grade math was useful?

- Check if `<repo-dir>/lvcs/patches/<desired-patch>.json` exists.
  - If no, exit with failure.
- Read the patch JSON file.
- Delete the patch JSON file.
- Make a set (`to-delete`) of every hash in the deleted patch file.
- For every remaining patch in `<repo-dir>/lvcs/patches`,
  - Make a set (`in-use`) of every hash in the current
  - `to-delete` becomes `to-delete - in-use`
- For every hash that still in `to-delete`,
  - We know that no other patch uses it. Therefore, it's safe to delete.
  - Delete `<repo-dir>/lvcs/files/<hash>`