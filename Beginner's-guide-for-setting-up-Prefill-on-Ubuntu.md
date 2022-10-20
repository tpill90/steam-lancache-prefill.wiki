# Beginner's guide for setting up SteamPrefill on Ubuntu <br>
This small guide is written to help starters in Linux download SteamPrefill on their lancache caching server. <br>
**Prerequisites:** _(These can be downloaded using `apt-get [name of package]` , ie. `apt-get curl`)_
- Curl
- Jq
- Unzip

**Commands to execute:**
<br>(For this first command you need the link to the **raw version** of the `update.sh` script. This can be found in scripts/update.sh and then clicking the raw button in the top right)
- `Curl -o updatePrefill.sh --location https://raw.githubusercontent.com/tpill90/steam-lancache-prefill/master/scripts/update.sh`
- Chmod +x updatePrefill.sh
- ./updatePrefill.sh

SteamPrefill is now installed on your machine, don't forget to run `chmod +x ./SteamPrefill` to give execution permissions. After this you can run SteamPrefill with the commands as shown in [Detailed command usage](https://github.com/tpill90/steam-lancache-prefill/wiki/Detailed-Command-Usage)