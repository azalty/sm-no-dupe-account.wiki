This wiki page learns you how to download and update NDA properly.

## Download instructions
* Download the [latest stable release](https://github.com/azalty/sm-no-dupe-account/releases/latest) by downloading the file that looks like `sm-no-dupe-account-X.X.X.zip`
* Download the optional plugins if you don't have them and if want them, here is a tip:
  * **SteamWorks** (optional-SteamWorks-X.X.X.zip) allows you to make web requests, for example to the Steam API or to the VPN detection API. _It is recommended to download it, as most features of NDA need it. Make sure you don't have it installed already._
  * **DiscordAPI** (optional-DiscordAPI-X.X.X.zip) allows the plugin to send discord webhooks to your discord server, to warn you that someone is using a VPN, or someone is community banned for example (you can configure it in the config file). _It is optional, and you should only really install it if you want discord webhooks._
* Read the release page to see if there is any instruction or note.
* Merge all the folders along with their content inside `addons/sourcemod/`, except the `.github` folder.
* Configure `addons/sourcemod/configs/no_dupe_account.cfg` to your liking. Every info you need is written inside, as well as some examples. If you still need help, [open an Issue](https://github.com/azalty/sm-no-dupe-account/issues/new/choose)!
* Load the plugin using these commands:
  * Load from the server's console: `sm plugins load no_dupe_account`
  * Load from your in-game console: `sm_rcon sm plugins load no_dupe_account` (rcon permission required: `m` or `z` flag)
* Loading the plugin will create another config file. Go to `cfg/sourcemod/no_dupe_account.cfg` and edit the variables. Every info is given inside it. You might also want to [read the FAQ](https://github.com/azalty/sm-no-dupe-account/wiki/FAQ).
  * You can also edit `cfg/sourcemod/no_dupe_account_advanced.cfg`, but the default values should work fine.
* [Read the Database guide](https://github.com/azalty/sm-no-dupe-account/wiki/Database-guide) if you want to set-up a database. It is not required, but it allows the plugin to cache your player's values in order to avoid doing a lot of requests. It also allows your players to make their profile private again while still being able to join your server in case you required them to make their profile public.
* Reload the plugin using these commands:
  * Reload from the server's console: `sm plugins reload no_dupe_account`
  * Reload from your in-game console: `sm_rcon sm plugins reload no_dupe_account` (rcon permission required: `m` or `z` flag)

Congratulations 🎉! You have finished!

---

## Updating
Updating NDA efficiently and without breaking anything can be a little hard too if you don't know what you're doing.\
Just follow those instructions:
- Follow the download instructions as usual, but manually edit your config file inside the `configs` folder instead of merging it if you want to keep your config (in case it changed).
- If NDA is already started, reload it. If not, load it (check the commands in the Download instructions). NDA supports late-loading (loading mid-game, without restarting the server or changing map)
- Config your cvars config file `cfg/sourcemod/no_dupe_account.cfg` (and `cfg/sourcemod/no_dupe_account_advanced.cfg` if you want to) if any cvar has been added/updated (reload NDA after that if you modified this file).

To update to a Beta version, check the [Beta versions wiki page](https://github.com/azalty/sm-no-dupe-account/wiki/Beta-versions)