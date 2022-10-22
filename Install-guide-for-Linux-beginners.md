
This small guide is written to help beginners to Linux download SteamPrefill on their lancache caching server. 

## Installing Prerequisites

Prior to installing **SteamPrefill** we will need to make sure that `curl`, `jq`, and `unzip` are already installed on our system.
Depending on your machine's configuration, this software may or may not already be installed.  Regardless, the following steps
will ensure that everything needed is successfully installed.  

> **Note**
> These steps assume that you are using Ubuntu/Debian.  Depending on which Linux distro you are using, you may have to use slightly different commands.

To run the following commands, open up a new **terminal** session, and enter the following:

```bash
# Makes sure that the latest app versions will be installed
apt-get update

# Installs the required software
apt-get install curl jq unzip -y
```

> **Warning**
> You may run into a "permission denied" error when running `apt-get install`, and will need to prefix the command with `sudo`.

Once the install command has finished successfully, we can move on to installing **SteamPrefill**.

## Installing SteamPrefill

We will be using a script to assist with installing **SteamPrefill** for the first time.  
This will be helpful as it will save us from running several manual steps.



For this first command you need the link to the **raw version** of the `update.sh` script. This can be found in scripts/update.sh and then clicking the raw button in the top right
- `curl -o update.sh --location https://raw.githubusercontent.com/tpill90/steam-lancache-prefill/master/scripts/update.sh`
- `chmod +x update.sh`
- `./update.sh`

**SteamPrefill** is now installed on your machine, don't forget to run `chmod +x ./SteamPrefill` to give execution permissions. 

## Next Steps

If you are new to **SteamPrefill** and would like an introductory tutorial, see [Getting Started](https://github.com/tpill90/steam-lancache-prefill#getting-started)

Alternatively, to see all of the features that **SteamPrefill** offers, take a look at [Detailed command usage](https://github.com/tpill90/steam-lancache-prefill/wiki/Detailed-Command-Usage)