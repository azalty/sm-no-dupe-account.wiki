Beta versions are versions that are not officially out and marked as **"stable"**.

## Where do I find them?
They can be found and downloaded in the "main" branch of the repository: https://github.com/azalty/sm-no-dupe-account

You can download the beta version by clicking here: https://github.com/azalty/sm-no-dupe-account/archive/refs/heads/main.zip (or the green "Code" button -> Download ZIP)

**The main branch will always contain the latest release, stable or beta:\
If the latest release is a stable one, it'll be the same as downloading it from [the releases page](https://github.com/azalty/sm-no-dupe-account/releases)\
If the latest release is a beta one, it'll contain the beta one**

Older beta versions are harder to find and download. You shouldn't bother with that, and you should [create an issue](https://github.com/azalty/sm-no-dupe-account/issues/new/choose) if you need help or if you want to report a bug.

## Installation instructions
1. [Download the latest beta version (if available)](https://github.com/azalty/sm-no-dupe-account/archive/refs/heads/main.zip)
2. Open sm-no-dupe-account-main
3. Merge all the folders along with their content inside `addons/sourcemod/`, except the `.github` folder. Manually edit your config file inside the `configs` folder instead of merging it if you want to keep your config (in case it changed).
4. Ignore every other file (LICENSE, README.md)
5. If any new cvar have been added, back up your `cfg/sourcemod/no_dupe_account.cfg` file by renaming it like `no_dupe_account.old.cfg`. Follow the next instructions after that.
6. If NDA is already started, reload it. If not, load it. NDA supports late-loading (loading mid-game, without restarting the server or changing map)
7. If you backed up your cfg/ config file, edit the new one that have just been created. Help yourself with your old config file. After editting this config file, reload the plugin again.

Commands:
- Reload from the server's console: `sm plugins reload no_dupe_account`
- Reload from your in-game console: `sm_rcon sm plugins reload no_dupe_account` (rcon permission required: `m` or `z` flag)
- Load from the server's console: `sm plugins load no_dupe_account`
- Load from your in-game console: `sm_rcon sm plugins load no_dupe_account` (rcon permission required: `m` or `z` flag)

## Warnings about beta versions
Downsides:
- Could contain some developer logging
- Could have bugs
- Less tested than stable versions

Advantages:
- Often contain fixes for previous bugs that are still present in "stable" releases, or more logging to help solving those bugs
- Could have new features that aren't released yet

We try to avoid bugs in the beta versions too, but not as much as stable versions.\
Some beta versions might be pushed without being tested before.

## Should I switch to a beta version?
If you're happy with your current stable version, no.

However, if a bug you have is fixed in the latest beta version (check [Issues](https://github.com/azalty/sm-no-dupe-account/issues)) or if a new feature you really want is in the beta, you can switch to it.

Try to take some time to see if the beta version is currently pretty stable, and be aware that bugs might be present!\
Please always try to report bugs you find.

## Thanks!
Thanks to everyone that uses beta versions and that give feedback about it!\
It helps me to develop NDA even more with new features and bug fixes!