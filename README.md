# Playstation 5 JailBreak

<details>
<summary><h2>Pre-requisites</h2></summary>

- A computer with python 3.x installed
- A PS5 with a firmware up to version 13.60
- An internet connection
- A USB drive (either a SSD or a USB stick) formatted in FAT32/exFAT
</details>

<details>
<summary><h2> Step 0: Disable your VPN </h2></summary>
If your computer is connected to a VPN, please disable it before proceeding.
</details>

<details>
<summary><h2>Step 1: Download files</h2></summary>

<details>
<summary><h3>Step 1.1: Download WebKit Autoloader</h3></summary>

<details>
<summary><h4>Step 1.1.a: Linux / BSD / apple computer</h4></summary>
Scroll to the bottom of the page, then download the file having a name ending with ".py" from: https://github.com/itsPLK/ps5-webkit-autoloader/releases/latest
If asked, choose the "Downloads" folder of your user.
</details>

<details>
<summary><h4>Step 1.1.b: Windows</h4></summary>
Scroll to the bottom of the page, then download the file having a name ending with ".exe" from: https://github.com/itsPLK/ps5-webkit-autoloader/releases/latest
</details>

</details>

<details>
<summary><h3>Step 1.2: Activate WebKit Autoloader on your computer</h3></summary>

<details>
<summary><h4>Step 1.2.a: Linux/ BSD / apple computer</h4></summary>
Open your terminal application and run the following command:

```sh
filename=$(ls -1 "$HOME/Downloads" | grep "webkit-autoloader-host" | grep "py"); sudo python3 "$HOME/Downloads/$filename"
```

NOTE: You will be asked for a password. It is safe to enter.

You will see something like this:

```

   ┌────────────────────────────────────────────────────┐
   │            PS5 WEBKIT AUTOLOADER v0.9.0            │
   │               PS5 User's Guide host                │
   │              serving embedded bundle               │
   └────────────────────────────────────────────────────┘

[+] Spoofing manuals.playstation.net -> 192.168.178.50
    everything else gets NXDOMAIN (blocks PSN and update prompts)
[+] Serving embedded in-memory bundle
[+] DNS on UDP 53
/home/user/Downloads/webkit-autoloader-host_v0.9.0.py:35107: DeprecationWarning: ssl.TLSVersion.TLSv1 is deprecated
  ctx.minimum_version = ssl.TLSVersion.TLSv1
[+] HTTPS on TCP 443 (self-signed)

[+] Set the PS5 DNS to 192.168.178.50
    Settings -> Network -> Settings -> Set Up Internet Connection
    -> Set Up Manually -> DNS Settings -> Primary DNS

[+] Waiting for the PS5. Open Settings -> User's Guide when ready.


```

**Write down the numbers from the line "Set the PS5 DNS to "**, as you will need them.  In my case, the numbers are: 192.168.178.50

**Keep the window open**

</details>

<details>
<summary><h4>Step 1.2.b: Windows computer</h4></summary>
Go to your Downloads folder, find the webkit-autoloader-host exe file and double click it.
You will see a blue window, alerting you that "Windows protected your PC". There is a small underlined "More info" text. Click it. Once you do, you will see a "Run anyway" button appearing at the bottom of the window. Click the "Run anyway" button.
Another window, this time from Windows Security, will appear. It will ask you whether to allow access to public and private networks to the webkit autoloader. Click "Allow". Then, you will see a terminal window displaying something like this:


```

   ┌────────────────────────────────────────────────────┐
   │            PS5 WEBKIT AUTOLOADER v0.9.0            │
   │               PS5 User's Guide host                │
   │              serving embedded bundle               │
   └────────────────────────────────────────────────────┘

[+] Spoofing manuals.playstation.net -> 192.168.178.50
    everything else gets NXDOMAIN (blocks PSN and update prompts)
[+] Serving embedded in-memory bundle
[+] DNS on UDP 53
webkit-autoloader-host_v0.9.py:35107: DeprecationWarning: ssl.TLSVersion.TLSv1 is deprecated
  ctx.minimum_version = ssl.TLSVersion.TLSv1
[+] HTTPS on TCP 443 (self-signed)

[+] Set the PS5 DNS to 192.168.178.50
    Settings -> Network -> Settings -> Set Up Internet Connection
    -> Set Up Manually -> DNS Settings -> Primary DNS

[+] Waiting for the PS5. Open Settings -> User's Guide when ready.


```

**Write down the numbers from the line "Set the PS5 DNS to "**, as you will need them. In my case, the numbers are: 192.168.178.50

**Keep the window open**
</details>

</details>

<details>
<summary><h3>Step 1.3: Activating the Jailbreak on the PS5 for the first time</h3></summary>

- Turn on the PS5
- Go to Settings
- Go to Network
- Settings
- Toggle on the "Connect to the internet" switch
- Set up internet connection
- If you have previously connected to a network, select it with the analog stick, then click the "Options" (formerly known as start) button and choose "Forget"
- Go to the bottom, and find Set Up Manually. Choose it with X
- Choose WiFi if you are not using a wireless connection, otherwise choose "Ethernet"
- Choose "Enter Manually"
- Immediately use the analog stick to choose "DNS Settings" and press X to change the choice from "Automatic" to "Manual"
- Insert the numbers, including the dots, you wrote down at step 1.2 for the "Primary DNS" field
- Leave the "Secondary DNS" field to 0.0.0.0
- (WiFi only) Navigate to the top of the page, to the SSID field, and enter the name of your WiFi network
- (WiFi only) Change the Security Method from "None" to "WPA-Personal/WPA2-Personal/WPA3-Personal"
- (WiFi only) Then, in the "Password" field, enter the WiFi password
- Then, press X on "Done"
- After doing this, you will see that the PS will be able to connect to your PC, but not to the wider internet (It will have "Failed" status for Internet. This is **INTENDED**)
- Head back to the main settings page by pressing the circle button O
- Go to the first option: "Guide & Tips, Health and Safety, and Other Information"
- Choose "Guide and Tips" from the left-hand side
- Choose "User's Guide" from the right-hand side
- NOTE: At this point, you will see text appearing on the computer window we left open at step 1.2
- You will see an alert saying "The security of the page can't be confirmed. The certificate provided by the server is invalid. Do you want to display the page?". Select Yes
- Wait a few seconds for the jailbreak process to successfully completely on your PS5
- Once the process of the WebKit Autoloader installation is complete, we can disconnect from the internet
- Back to settings, we can choose "Network" again
- In the left pane, choose "Settings"
- In the right pane, switch the "Connect to the Internet" toggle **OFF**
- Congratulations, you now have a jailbroken PS5

</details>

<details>
<summary><h3>Step 1.4: Re-enabling the Jailbreak</h3></summary>
The Jailbreak needs to be re-enabled every time the PS5 is shut down/restarted. Follow the steps below:
- Turn on the PS5
- Navigate to the "Media" section
- Find the "WebKit Autoloader" application
- Wait for the installation to complete
</details>


<details>
<summary><h3>Step 1.5: Download plugins and applications for Jailbroken PS5</h3></summary>
There are useful plugins that every PS5 would benefit from having installed

<details>
<summary><h3>Step 1.5.1: Shadow Mount plus plugin (mandatory)</h3></summary>
This plugin allows the PS5 to load external USB drives/sticks.
Back at your computer: 
- Go to: https://github.com/drakmor/ShadowMountPlus/releases/latest
- Scroll down to the bottom of the page
- Download shadowmountplus.elf
- Copy shadowmountplus.elf to the USB drive/stick (in the main directory, not in a subfolder)
</details>

<details>
<summary><h3>Step 1.5.2: Kstuff plugin (mandatory)</h3></summary>
This plugin allows you to run backup games.
Back at your computer:
- Go to: https://github.com/EchoStretch/kstuff-ng/releases/latest
- Scroll down to the bottom of the page
- Download kstuff.elf
- Copy kstuff.elf to the USB drive/stick (in the main directory, not in a subfolder)
</details>

<details>
<summary><h3>Step 1.5.3: NanoDNS plugin (mandatory if you connect the PS5 to the internet)</h3></summary>
This plugin allows you to connect the PS5 to the internet, without connecting to Sony's servers
Back at your computer:
- Go to: https://github.com/drakmor/nanoDNS/releases/latest
- Scroll down to the bottom of the page
- Download nanodns.elf
- Copy nanodns.elf to the USB drive/stick (in the main directory, not in a subfolder)
</details>

<details>
<summary><h3>Step 1.5.4: ProsperoEden-Encore application (optional)</h3></summary>
This plugin allows you to run Nintendo Switch backups on your PS5
Back at your computer:
- Go to: https://github.com/niakw/ProsperoEden-Encore/releases/latest
- Scroll down to the bottom of the page
- Download Eden-Encore-56293953-FTP-PPSA99008.zip
- On your USB drive/stick, create a folder named `homebrew` (all lowercase, it's important)
- Extract the contents of Eden-Encore-56293953-FTP-PPSA99008.zip to the USB drive/stick's "homebrew" folder
</details>

<details>
<summary><h3>Step 1.5.5: RetroArch application (optional)</h3></summary>
This plugin allows you to run games from previous consoles on your PS5.
Back at your computer:
- Go to: https://github.com/niakw/ProsperoEden-Encore/releases/latest
- Scroll down to the bottom of the page
- Download PS5_RetroArch.zip 
- On your USB drive/stick, create a folder named `homebrew` (all lowercase, it's important)
- Extract the contents of PS5_RetroArch.zip to the USB drive/stick's "homebrew" folder
</details>
  
</details>

</details>

<details>
<summary><h2>Step 2: Install plugins on PS5</h2></summary>
Not yet completed
</details>
