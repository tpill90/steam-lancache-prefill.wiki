# Install guide for Linux beginners

This small guide is written to help beginners to Linux download SteamPrefill on their lancache caching server. 

## **Prerequisites:** 

- `curl`
- `jq`
- `unzip`

### Checking for prerequisites

Prior to installing **SteamPrefill** we will need to make sure that required dependencies are already installed on our system.

To check if an application is already installed in Linux, we can use the following command `command -V <application name>`.
For example if we run `command -V curl`, and `curl` is already installed, then the following output is expected :

<img src="images/LinuxBeginnerGuide/CommandExists.png" width="420" alt="Command found"/>

However if the application is not installed, then the output will specify that the application was not found.

<img src="images/LinuxBeginnerGuide/CommandDoesntExist.png" width="420" alt="Command doesn't exist"/>

In addition to `curl`, run the previous commands with `jq` and `unzip` as well, noting down which ones are not installed.  We will install any missing applications in the next step.

### Installing missing prerequisites

Debian, ubuntu - `apt-get install curl jq unzip`
red hat, centos - yum

These can be downloaded using `apt-get [name of package]` , ie. `apt-get curl`

**Commands to execute:**
<br>(For this first command you need the link to the **raw version** of the `update.sh` script. This can be found in scripts/update.sh and then clicking the raw button in the top right)
- `Curl -o updatePrefill.sh --location https://raw.githubusercontent.com/tpill90/steam-lancache-prefill/master/scripts/update.sh`
- Chmod +x updatePrefill.sh
- ./updatePrefill.sh

SteamPrefill is now installed on your machine, don't forget to run `chmod +x ./SteamPrefill` to give execution permissions. After this you can run SteamPrefill with the commands as shown in [Detailed command usage](https://github.com/tpill90/steam-lancache-prefill/wiki/Detailed-Command-Usage)