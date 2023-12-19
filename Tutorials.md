
## Windows

### Setting up NSSM to Auto-start Caddy

1.Please add Caddy and NSSM to your enviroment variables shown [here](https://github.com/DevilsDesigns/Youtube-Docs/wiki/Tutorials#setting-up-php-7x)

2. Open an administrative powershell

![image](https://github.com/DevilsDesigns/Youtube-Docs/assets/35183970/0123715b-a4e3-4bf6-9cc9-6c76420a5e32)

3. Type commmand below to register a service

`nssm install Caddy`

4. Now it will show NSSM GUI

![image](https://github.com/DevilsDesigns/Youtube-Docs/assets/35183970/dfa654e9-97f7-42e3-8823-0bfee141c7cf)

5. Configure like below

![image](https://github.com/DevilsDesigns/Youtube-Docs/assets/35183970/974876ea-ca08-4b18-90c3-3fd890fd4fcd)

Path= Your Caddy.exe (IE `C:\Tools\Caddy\caddy.exe`)

Startup Directory= Your Root Caddy folder (IE `C:/Tools/Caddy`)

Arguments= this will be the command your run to start caddy in the background

(IE `run --config Caddyfile`)

When done it should look like this 

![image](https://github.com/DevilsDesigns/Youtube-Docs/assets/35183970/a3f7d5f2-87aa-4456-80a3-50cccb215cdd)

6. Now Select Install Service

7. Start the service in the administrative powershell by running 

`nssm start caddy` (so if you name it something else in the nssm install myappname it will be nssm install sonarr to setup in nssm gui and nssm start sonarr to auto start the service)

8. You can check to see if its running succesful by typing 

`nssm status Caddy`

9. To restart it 

`nssm restart Caddy`

10. To stop the service 

`nssm stop Caddy`

### Setting up a SMB/Samba Share on Windows

**NOTE YOU WILL NEED A LOCAL WINDOWS USER THIS WILL NOT WORK WITH A EMAIL LOGIN TO WINDOWS**
HERES A TUTORIAL IF YOU WANT

[How to Change Windows Email to Local User](https://support.microsoft.com/en-us/windows/switch-from-a-local-account-to-a-microsoft-account-395203bf-9f1b-eb24-b042-5b8dae6c1d20)

1. Go to this PC and right click the drive you want and select Properties

![image](https://user-images.githubusercontent.com/35183970/217380639-e59578b8-de8b-44fc-a408-13f6ce6a45fe.png)

2. Go to the sharing tab and click share

![image](https://user-images.githubusercontent.com/35183970/217380867-ff952fa2-afb9-43ac-bfe5-471719cac3c1.png)

3. Then click on advanced sharing 

![image](https://user-images.githubusercontent.com/35183970/217381079-b0b4a53b-e774-4fd4-8b46-f0ca2385d975.png)

4. Name the Share whatever you would like it to be

![image](https://user-images.githubusercontent.com/35183970/217381130-9f6c70ec-478c-477d-bf5e-325da3834bf2.png)

5. Click on permission and add a couple of users to this share

6. Add Network Service, Local Service, Guests 

![image](https://user-images.githubusercontent.com/35183970/217381307-96ad0a9f-7779-4c77-bd66-65bd4ed1106d.png)

7. To do this click Add and select the advanced on the bottom

![image](https://user-images.githubusercontent.com/35183970/217381503-54187fd4-d5df-46cc-9a6c-752b7d129960.png)

8. Click Find Now

![image](https://user-images.githubusercontent.com/35183970/217381574-9f0a8fd3-ff84-44c9-81f5-87219c7749b5.png)

9. Select the 3 accounts from step 6 and add them to your permissions

![image](https://user-images.githubusercontent.com/35183970/217381726-149ba3b6-3aa3-4ecd-8500-272d7e3786d2.png)

10. Then Click Ok

![image](https://user-images.githubusercontent.com/35183970/217381826-637e9162-1fa7-488d-a618-2d31bbaab9c2.png)

11. Then Click Allow all on the 3 added account permissions

![image](https://user-images.githubusercontent.com/35183970/217381913-e8759158-54d1-47aa-9dca-14e458dbb561.png)

12. Test to see if it works grab another windows PC or on your phone through a Samba client and type your internal ip of your samba share pc

my internal ip of my pc is `192.168.1.111`
so i type into my folder search bar `\\192.168.1.111` if you see your share your all set.

![image](https://user-images.githubusercontent.com/35183970/217382207-02a5e92f-4d34-4979-8a52-64c3c9501168.png)


### Nextcloud Setting up SMB/Samba Share
1. Login in as Adminstrator
2. Click on Apps

![image](https://user-images.githubusercontent.com/35183970/217377973-569dd46c-a184-46c6-905a-5ada046d487c.png)

3. Enable External Storage and SMB Connection Test

![image](https://user-images.githubusercontent.com/35183970/217378197-d674308d-43ad-45c7-a059-b5edcbf4de3b.png)

![image](https://user-images.githubusercontent.com/35183970/217378244-35175574-2c91-498a-859b-44704f686272.png)

4. Go into your docker-desktop and click on your nextcloud container and select the three dots where your nextcloud instance is shown and select terminal

![image](https://user-images.githubusercontent.com/35183970/217378487-1a77d05e-1d6e-49f4-b1ae-2ca4f60ba206.png)

5. Run the Following commands in terminal

`apt update`

`apt upgrade`

`apt install nano`

`apt install smbclient`

`apt install smbclient libsmbclient-dev`

![image](https://user-images.githubusercontent.com/35183970/217380082-d2057369-d7dc-4eba-9f95-b729196bbfb5.png)

5. Click on Administrative Settings

6. Under Adminstration select smb test

7. Type like below

Hostname: 192.168.1.111 (THIS WILL BE YOUR INTERNAL PC's IP)
User: DemonWarrior (THIS WILL BE YOUR WINDOWS LOCAL USER)
Workgroup: Workgroup
Password: @@@@@@@ (THIS WILL BE YOUR WINDOWS LOCAL USER PASSWORD)
Share: Jellyfin-Media (THIS WILL BE WHAT YOU NAMED YOUR SAMBA SHARE IN STEP 4 OF CREATING YOUR SAMBA SHARE)

![image](https://user-images.githubusercontent.com/35183970/217377872-2c342a7f-6e43-4c5c-9cd2-680eeb39fe92.png)

8. Once you have succesfully loaded your Samba Test go to Adminstration ---> External Storage

Copy the settings from your Samba test to your external storage it should read.

![image](https://user-images.githubusercontent.com/35183970/217383771-6214b1c7-2864-42e2-a177-1dace4afc9b5.png)


### Wordpress Install on Windows

[![How to Install Wordpress + Caddy Natively on Windows](https://img.youtube.com/vi/0A03C_NlMy0/0.jpg)](https://www.youtube.com/watch?v=0A03C_NlMy0)

#### Downloads

[NSSM](https://nssm.cc/release/nssm-2.24.zip)

[Wordpress](https://wordpress.org/download)

[PHP 7.4](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbUlNZEU4dkE2bmVPMlN4WTFfOVJiOEFNU29DZ3xBQ3Jtc0tuMUdUQWp4SWhUNEM4VTRxblZvSEtqZDBOUGRlcnA5MXBGMXNCeldLdklYRTdRR3pzYk5KMDhFTTl6cEdiTG1jYVk4OXRvbU5JTmZaVzdva0lIVGhVX2VneHJlWGxFUEY4WHZXNUN6R3VjOElmaHlLVQ&q=https%3A%2F%2Fwindows.php.net%2Fdownloads%2Freleases%2Fphp-7.4.33-nts-Win32-vc15-x64.zip&v=0A03C_NlMy0)


**MAKE SURE YOU DOWNLOAD THE RC (RELIABLE CHANNEL) MSI**
**RUN THE GUI MSI Installer**
[MariaDB](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbTM1cS05N3cyNGhpNXV5Y0U3Q3hqN1VRSlJlQXxBQ3Jtc0tsOGFqa29zWHQwcnhFY3VldlMxWlNuM05JQ1JZR3owUHd5WUZHSXM2T0lDN3JiYy1pWTZtSUl6dnI0WU9veHFrOFZ0WVl6Y0NYc29qQ3E3Zm04ZHNVTXEybG10aUVwUHFQUTVxRjgwT2NTaXdWOEVmdw&q=https%3A%2F%2Fmariadb.org%2Fdownload%2F%3Ft%3Dmariadb%26p%3Dmariadb%26r%3D10.11.1%26os%3Dwindows%26cpu%3Dx86_64%26pkg%3Dmsi%26m%3Dacorn&v=0A03C_NlMy0)


#### Setting Up PHP 7.X

1. Create a Directory in your C:\ for Tools IE. C:\Tools
2. Create two subdirectories in Tools
    2.1 NSSM
    2.2 php 
3. Extract php-7.xx insides to another directory
4. Extract NSSM.exe from \nssm-2.24\win64 to `C:\Tools\NSSM`

ie. C:\Tools\php

Add it to the enviroment variable paths
1. Search Advanced System Settings
 
 ![image](https://user-images.githubusercontent.com/35183970/213555428-c619d95f-58c6-4061-98a5-18b2e32bed7e.png) 

2. Select Enviroment Variables

![image](https://user-images.githubusercontent.com/35183970/213555578-278734bc-3658-40d8-ab41-215bbd49b9d8.png)

3. Select System Variables Path by double clicking

![image](https://user-images.githubusercontent.com/35183970/213555654-d7bc0204-cedc-4de2-853e-7bdc3fc2b645.png)

4. Add a New Path and type `C:\Tools\php`
5. Add another new path this time for NSSM `C:\Tools\NSSM`
6. Select OK
7. Select OK again
8. Then Select OK to cloe the systemp properties box
9. Close all Powershells and Terminal Windows So these settings Save

Uncomment These Settings
IE. Removing # from before each line
You can Search in Your Text Editor by Clicking CTRL+ F

```
*PHP.ini Settings*

    Navigate to the “increase memory_limit” line in the file and change the value from 128M to 512MB.
    The next step is to uncomment the following lines by removing ‘;’ before the lines. For example the “;extionsion_dir=ext” should become “extionsion_dir = ext”.
    Similarly uncomment the following lines by removing ‘;’ from the beginning of the line.

extension=bz2
extension=curl
extension=ffi
extension=fileinfo
extension=gd2
extension=gettext
extension=gmp
extension=intl
extension=mbstring
extension=exif
extension=mysqli
extension=odbc
extension=openssl
extension=pdo_mysql
extension=pdo_odbc
extension=pdo_sqlite
```


#### Setting up PHP-CGI

1. Open up an Administrative Powershell.
2. type inside that powershell `NSSM install PHP`
3. Add to Path 
   
   3.1 `C:\Tools\php\php-cgi.exe`
   
   Add to Startup Dirctory
    
    3.2 `C:\Tools\php`
   
   Add to Argument
    
    3.3 `-b 127.0.0.1:9000`
4. Click Save
5. Start the Service
   `nssm Start php`

#### MariaDB Setup


*RUN THE GUI MSI Installer*

1.TUTORIAL (FOLLOW STEPS 1-4)
       
  [MariaDB Install Guide](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbWl1SGRXNEMtTUFldVh2eGEweURDWm9MOUVNQXxBQ3Jtc0tsZk5HTFhCUm13eVF0M2p5QXlIREh5cWVFT3FHcnVTZkhDZ0ZUT01ZOWhiWWl2U1Y3bmN4bW9PdTRSSjdFSFdQNmVDdE1VWUtaamh4RE5kdTJhZHRhbnBreThjZFZVOFdKTWpPNGEwSUdma2YtZXhMTQ&q=https%3A%2F%2Fmariadb.org%2Fdownload%2F%3Ft%3Dmariadb%26p%3Dmariadb%26r%3D10.11.1%26os%3Dwindows%26cpu%3Dx86_64%26pkg%3Dmsi%26m%3Dacorn&v=0A03C_NlMy0)

2. TYPE MARIADB INSIDE YOUR SEARCH BAR

![image](https://user-images.githubusercontent.com/35183970/213558042-716e6651-39f1-4516-aead-341be0182cf9.png)

3. TYPE THE PASSWORD YOU CREATED in your installation
4.THEN Edit To Your liking
```
CREATE DATABASE wordpress;
use wordpress;
CREATE USER 'user'@'localhost' IDENTIFIED BY 'pass12345678?';
GRANT ALL ON *.* TO 'user'@'localhost';
flush privileges;
```
5. **If you cant remember your password for your MYSQL User* Use this command**

`DROP USER 'devilsdesigns'@'localhost';`

**Then re-enter this below**

```
use wordpress;
CREATE USER 'user'@'localhost' IDENTIFIED BY 'pass12345678?';
GRANT ALL ON *.* TO 'user'@'localhost';
flush privileges;
```

#### Setting up Caddy

**Caddyfile Download**

[Wordpress Caddyfile](https://github.com/DevilsDesigns/Youtube-Docs/blob/main/Caddy-Examples/Wordpress/Caddyfile)

**Running Caddy inside the Caddy.exe Directory**

1. `cd C:\Caddy\Directory`
    ie. cd C:\Tools\Caddy

2. Running Caddy Manually
3. `./caddy run --config Caddy`
4. **Accept both permissions if a windows Pops up**

### WP Reverse Proxy with a Dynamic IP with CloudFlareDDNS

**Downloads**

[CloudFlare DDNS](https://github.com/wyattjoh/cloudflare-ddns/releases)

#### Setting up A Name Record
1. Download Cloudflare DDNS from github and extract it to a directory of your choice ie. `C:\Tools\CloudflareDDNS`

2. Open https://dash.cloudflare.com/ and select your domain

3. Click DNS on the side bar 

![image](https://user-images.githubusercontent.com/35183970/215296063-666a2625-e377-4b03-878f-4856695da230.png)

4. Click add a Record

![image](https://user-images.githubusercontent.com/35183970/215296074-272ba4a3-759c-4c66-9ec4-6f367b1d3f3d.png)

5. Go to https://ipchicken.com/ and copy your external ip into the A NAME ie.

![image](https://user-images.githubusercontent.com/35183970/215296110-3cc4af57-e544-4726-9b6a-d2710eb51296.png)

6. Click Save

#### Getting an API Key


1. Go to Overview in the right Hand Menu

![image](https://user-images.githubusercontent.com/35183970/215296144-c99839f2-bf53-4397-b9e0-a47a0d202d18.png)

2. Scroll Down till you see get API Token and click it

![image](https://user-images.githubusercontent.com/35183970/215296159-911009a0-de4b-4f0f-8f68-d758af348a71.png)

3. Click Create a Token

![image](https://user-images.githubusercontent.com/35183970/215296175-26bfe947-0d46-442a-9861-13f24f63611b.png)

4. Scroll down and select Custom Token

![image](https://user-images.githubusercontent.com/35183970/215296224-f911035a-0f96-4426-8673-43cdd7bf0e53.png)
 
5. Name the Token, Give it Zone, Zone, Read and then click add more and add Zone, DNS, Edit Like so

![image](https://user-images.githubusercontent.com/35183970/215296326-eae964e9-4f20-4132-98a6-07e554d2259e.png)

6. Then Click Create Token

7. Create Copy your token somewhere safe

![image](https://user-images.githubusercontent.com/35183970/215296333-b790ded6-84fd-46c6-93f0-b4911fb58284.png)

#### Running Cloudflare DDNS

1. type in powershell `cd C:\Tools\CloudflareDDNS`

2. Run this command after you edit the code to match yours

`./cloudflare-ddns --token your-cloudflare-api-key --domain home.yourdomain.com`

ie. `./cloudflare-ddns --token apkGKJHDkansjhcbsdjhc --domain home.demonwarriortech.com`

3. it should get a log like this

```
time="2023-01-28T17:54:39-06:00" level=info msg="updated record" content=123.123.123.123 name=home.ittechnut.com
PS C:\tools\cloudflareddns>
```
#### Autostartup CloudflareDDNS

1. Search Run in Windows

![image](https://user-images.githubusercontent.com/35183970/215296525-850af871-bae2-427d-b641-f4e73f564c89.png)

2. Type `shell:startup` and enter it will open a folder with your startup apps. These are all the apps that start when windows Starts

3. Right Click anywhere in empty space in your folder and click new ---> Text Documents and name it CloudFlareDDNS.bat **(Make sure You do Not save it as a .txt)**

![image](https://user-images.githubusercontent.com/35183970/215296594-5d2ac03c-570f-49a3-9993-3ba829d2744f.png)

4. Now open the text document and paste

```
C:\Tools\CloudFlareDDNS\cloudflare-ddns --token your-cloudflare-api-token--domain home.yourdomain.com
pause
```

ie.

```
C:\Tools\CloudFlareDDNS\cloudflare-ddns --token apkGKJHDkansjhcbsdjhc --domain home.demonwarriortech.com
pause
```

5. Click Save or CTRL+S

6. Run it and it should now be autorunning your background

##### Troubelshooting

1. If your having issues writing a cert try clearing your caddy certificates

2. Go to `C:\Users\YOUR-USERNAME\AppData\Roaming\Caddy`  remove all files inside the Caddy directory and retry


#### Troubleshooting
**IF ITS NOT LOADING**
#### Allow App Through Advanced Firwall
1. Go to Control Panel
2. Search Firewall and Select Windows Defender Firewall

![image](https://user-images.githubusercontent.com/35183970/213559749-38c2c954-b6dc-410f-9a49-37e053009b5a.png)

3. Select Advanced Settings

![image](https://user-images.githubusercontent.com/35183970/213559824-42e45c0b-6fbf-40d9-a48b-ef207d2bb2ce.png)

4. Click Inbouns Rules

![image](https://user-images.githubusercontent.com/35183970/213559889-d4b5babc-fd5f-4281-91e9-a1a3e76cc615.png)

5. Click New Rule

![image](https://user-images.githubusercontent.com/35183970/213559970-66286a1b-96bc-4f70-8723-fc38c68c3446.png)

6. Check Port

![image](https://user-images.githubusercontent.com/35183970/213560049-55e11cc7-2bfc-4e19-b9b0-d6a42fa47bc1.png)


7. Add TCP Ports 9000  **(IF YOU HAVENT ADDED CADDY PORT YET DO SO AS WELL FOR 443, 80, 2019)**

![image](https://user-images.githubusercontent.com/35183970/213560266-e7541f33-ccac-481d-b23a-4488f92d7373.png)

8. Leave Default Click Next

![image](https://user-images.githubusercontent.com/35183970/213560324-1f5967a7-99ea-4865-a6b3-dbfb13244b14.png)


9. Leave Default Click Next

![image](https://user-images.githubusercontent.com/35183970/213560399-7dde8eb0-20dd-4026-b4e5-040b0c981b31.png)

10. Name the rule whatever you want

![image](https://user-images.githubusercontent.com/35183970/213560483-4553e086-acef-46ae-8241-deb9c1a1f315.png)

##### Checking Your Ports
1. Go to https://portchecker.co/ and see if your port 443 and 80 are open.
2. If they are not you need to make sure your router connected to your modem has those ports portforwarded for your computer hosting caddy.

Check out Our Discord if you need more help!
https://discord.gg/DtHUvGrp

### Installing Docker-Desktop in Windows

#### Enabled Windows Featured

**Requirements**
- Check to See if Virtualization is enabled in your bios

1. Open Task Manager and See if Virtualization is running

![image](https://user-images.githubusercontent.com/35183970/214379760-2a63886b-2a0c-48d1-b343-c8a4af61e308.png)

2. If it is on continue to step 3. If it is not you need to enable it in bios.

   2.1 Heres a good Tutorial for all Motherboard Manufacturers.  

[BIOS Intel Tutorial](https://www.isumsoft.com/computer/enable-virtualization-technology-vt-x-in-bios-or-uefi.html)

[BIOS AMD Tutorial](https://www.elevenforum.com/t/enable-or-disable-cpu-virtualization-in-uefi-bios-firmware-settings-on-windows-pc.4928/)

3. Turn Windows Features On

![image](https://user-images.githubusercontent.com/35183970/214376796-9c2d80ec-f0ab-45e0-ad78-7067a164aa66.png)

4. Turn on 

   4.1 Hyper-V
   4.2 Virtual Machine Platform
   4.3 Windows Hypervisor Platform
   4.4 Windows Subsystem Linux

![image](https://user-images.githubusercontent.com/35183970/214377364-7cde6b34-abb7-4fc1-b53d-c1011511c76c.png)

![image](https://user-images.githubusercontent.com/35183970/214377439-360d5e7c-e7af-4bac-93c7-da957390b4bc.png)

5. Reboot Your PC

#### Setting Up WSL2
1. Once Rebooted You can install your VM.
2. Go to MS Store and Search Ubuntu and select an install you want **I WOULD RECOMMEND THE LATEST UBUNTU CURRENTLY ITS 22.04**

![image](https://user-images.githubusercontent.com/35183970/214380880-a74efe95-22b9-4303-b6e9-2ad205eb9310.png)

3. Once installed open the Ubuntu 22.04 from the MS Store

4. Setting it up make a name (IT HAS TO BE ALL LOWER CASE)

![image](https://user-images.githubusercontent.com/35183970/214381679-2cb4ddcf-b264-4c33-98ca-10bf19a6767c.png)


5. Set a Password

![image](https://user-images.githubusercontent.com/35183970/214381766-6a4b1c17-6c7e-4727-bebc-3734de0fcafc.png)


6. Now Check What WSL Version in powershell your using

`wsl --list --verbose`

**YOU NEED TO BE WSL2**

7. Install WSL2 Update by running the Installer

[WSL2 Update Kernel](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)

8. Now Set the Default Kernel to WSL2 in powershell

`wsl --set-default-version 2`

9. Once that is done if it still has not updated to 2 run this command

`wsl --update`


##### TroubleShooting Installing WSL2
1. If your on Windows 10 and cannot enable or install WSL2 Use this installer

[WSL2 Manual Install](https://www.catalog.update.microsoft.com/Search.aspx?q=KB4566116)

2.  If running the `wsl --set-default-version 2` then try to apply it directly to your linux. So if my install running the `wsl --list --verbose` it says the name add that in the code ie. Ubunut-22.04 

`wsl --set-version Ubuntu-22.04 2`

#### Installing and Setting up Docker-Desktop

1. Download [Docker-Desktop](https://www.docker.com/products/docker-desktop/)
2. Click through the Installer
3. Once installed Run the Docker-Desktop **(NOT IT MAY TAKE SOME TIME TO FIRST START DEPENDING ON YOUR HARDWARE)** 


#### Extra Docker Setups Configs
##### Limiting Dockers RAM Usage

1. Navigate to `C:\Users\DESKTOP-USERNAME`
2. Edit .wslconfig in any text editor

add these line to it. This will limit it to 4GB you can set any number from 2GB-64GB

```
[wsl2]
memory=4GB
```
3. Restart Docker and it should update to the correct limit.

![image](https://user-images.githubusercontent.com/35183970/217377016-d8ecf6b4-5ddd-44c3-811b-64609d285ea6.png)


#### Docker-Desktop Troubleshooting
##### Docker-Desktop Not Starting 
1. If docker-desktop doesnt start after 10 Minutes ie. Showing the green background with the whale. Do these steps to fix it.

![image](https://user-images.githubusercontent.com/35183970/214384179-41aa86e1-07cb-4a0e-b94b-eb7122806105.png)

2. You need to Fully remove Docker-Desktop **RESTART COMPUTER**
3. Then re-install Docker Desktop

##### Docker-Desktop Not Saving Containers

If you are having issues with when you reboot  and it not saving your containers or completely corrupting All you need to do is 

1. You need to Fully remove Docker-Desktop **RESTART COMPUTER**
2. Then re-install Docker Desktop

This should fix the issue.

### Installing Nextcloud on Windows with Memories and Hardware Acceleration Transcoding


#### Installing Nextcloud


1. Make a directory inside C:\Tools called Nextcloud
2. You need to make 3 files inside your Nextcloud Directory. You can get the code that needs to go in these files from here. https://github.com/DevilsDesigns/Youtube-Docs/wiki/Docker-Compose-Examples#nextcloud
     - docker-compose.yml
     - supervisord.conf
     - nextcloud.ini
     - Dockerfile
it will look like this when done

![image](https://github.com/DevilsDesigns/Youtube-Docs/assets/35183970/96ad2a28-21f0-4bbe-8590-34dae68b1304)

3. We need to run our initial setup of nextcloud to do this we need to edit our docker-compose as seen in the video on youtube
4. Once we have edited this we have to wait for initial configurations and once it says loaded we can connect to localhost:9111
5. Set your Administrative Username for the Admin Account. Set your password for the admin account.
6. set your data directory to wherever you want your images/videos to be placed.
7. Set your mysql and database user and database password.
8. Set your DB from localhost to db:3306
9. Once all the categories are filled out click install. **(NOTE): Installation may take upwards of 15-20 minutes.**
10. Once installed we need to go to Apps and install Memories

#### Enabled Go-Vod

1. Now that Memories is installed we need to activate the go-vod in the compose for our nvidia GPU
2. It Should look like below once we uncomment the go-vod section

```
version: '2'

services:
  db:
    image: mariadb:10.6
    restart: always
    command: --transaction-isolation=READ-COMMITTED --log-bin=binlog --binlog-format=ROW
    volumes:
      - C:\Tools\Nextcloud\db:/var/lib/mysql
    environment:
      - MYSQL_ROOT_PASSWORD=SQLROOTPASSWORD
      - MYSQL_PASSWORD=MYSQLPASSOWRD
      - MYSQL_DATABASE=nextcloud
      - MYSQL_USER=nextcloud
  app:
    image: nextcloud:latest
    restart: always
    ports:
      - 9111:80
    links:
      - db
    volumes:
      - J:/Nextcloud:/data
      - J:/Nextcloud:/var/www/html
    environment:
      - MYSQL_DPASSWORD=MYSQLPASSWORD
      - MYSQL_DATABASE=nextcloud
      - MYSQL_USER=nextcloud
      - MYSQL_HOST=db
  #ONLY REMOVE THE # FOR HWA IF YOU HAVE A GPU AND WANT TO USE MEMORIES APP INSIDE NEXTCLOUD
  go-vod:
    image: radialapps/go-vod
    restart: always
    depends_on:
      - app
#    devices:
#      - /dev/dri:/dev/dri # VA-API (omit for NVENC)
    environment:
      - NEXTCLOUD_HOST=https://NEXTCLOUD.DOMAIN.COM
      - NEXTCLOUD_ALLOW_INSECURE=1 # (self-signed certs or no HTTPS)
    volumes:
      #this is where you want your files stored on nextcloud
      - J:/Nextcloud:/data
      #this is where your configs and all nextcloud system files are stored
      - J:/Nextcloud:/var/www/html      
      #only enable if you have a nvidia 1xxx or later and want to use it to transcode
    deploy:
      resources:
        reservations:
          devices:
          - driver: nvidia
            count: 1
            capabilities: [gpu]
```

3. Now we can run `docker compose up -d --force-recreate --remove-orphans` to recreate the container and remove old resources
5. We need to go into Adminstrative Settings ---> Memories ---> Binary Path and add in the connection address this
`go-vod:47788` like so 

![image](https://github.com/DevilsDesigns/Youtube-Docs/assets/35183970/4477cd8b-0560-4d07-8086-eb547680955a)

4. Now we can see if the hwa is working. So we need to go to Admin Settings on nextcloud ---> memories -->  make the transcoding section look like below

![image](https://github.com/DevilsDesigns/Youtube-Docs/assets/35183970/4712d296-85aa-4a2e-b91b-004e19b4cf4e)

![image](https://github.com/DevilsDesigns/Youtube-Docs/assets/35183970/48a74e59-a230-42ff-bd9d-cb7ce4845012)

5. Now that thats done. We need to test so input a video inside nextcloud photos or any directory and try to play it.
You should see two options when you select the gear icon

![image](https://github.com/DevilsDesigns/Youtube-Docs/assets/35183970/4f4b8d9b-df40-456a-95cf-e0c4bf556aca)
if you see this it is working correctly. Congrats!

You can also check docker desktop go-vod container and see if the logs say something alike to this


```
2023-12-19 00:12:38 2023/12/19 06:12:38 33w0pebs2le0-480p: /usr/local/bin/ffmpeg -loglevel warning -hwaccel cuda -i /var/www/html/data/__groupfolders/2/20231216_160438.mp4 -copyts -fflags +genpts -vf "format=nv12|cuda,hwupload,scale_cuda=force_original_aspect_ratio=decrease:passthrough=0:w=854:h=854" -map "0:v:0" "-c:v" h264_nvenc -preset p6 -tune ll -rc vbr -rc-lookahead 30 -cq 42 -temporal-aq 1 -map "0:a:0?" "-c:a" aac -ac 1 -start_number 0 -avoid_negative_ts disabled -f hls -hls_flags split_by_time -hls_time 3 -hls_segment_type mpegts -hls_segment_filename /tmp/go-vod/33w0pebs2le0-1296945068/480p-%06d.ts -force_key_frames "expr:gte(t,n_forced*3)" -
2023-12-19 00:12:40 2023/12/19 06:12:40 33w0pebs2le0-480p: recv 480p-000000.ts
2023-12-19 00:12:41 2023/12/19 06:12:41 33w0pebs2le0-480p: recv 480p-000001.ts
2023-12-19 00:12:42 2023/12/19 06:12:42 33w0pebs2le0-480p: recv 480p-000002.ts
2023-12-19 00:12:43 2023/12/19 06:12:43 ffmpeg-error: More than 1000 frames duplicated
2023-12-19 00:12:44 2023/12/19 06:12:44 33w0pebs2le0-480p: recv 480p-000003.ts
2023-12-19 00:12:45 2023/12/19 06:12:45 33w0pebs2le0-480p: recv 480p-000004.ts
2023-12-19 00:12:45 2023/12/19 06:12:45 33w0pebs2le0-480p: goal satisfied: 4
2023-12-19 00:12:46 2023/12/19 06:12:46 33w0pebs2le0-480p: resuming transcoding
2023-12-19 00:12:48 2023/12/19 06:12:48 33w0pebs2le0-480p: recv 480p-000005.ts
2023-12-19 00:12:49 2023/12/19 06:12:49 33w0pebs2le0-480p: recv 480p-000006.ts
2023-12-19 00:12:50 2023/12/19 06:12:50 33w0pebs2le0-480p: recv 480p-000007.ts
2023-12-19 00:12:51 2023/12/19 06:12:51 33w0pebs2le0-480p: recv 480p-000008.ts
2023-12-19 00:12:51 2023/12/19 06:12:51 33w0pebs2le0-480p: goal satisfied: 8
```

#### Building the Custom Dockerfile for FFMPEG & Facial Recognition

** We will now build our custom repo for with ffmpeg previews and facial recognition**
1. Open Terminal/Powershell and run inside C:\Tools\Nextcloud
```
docker build . -t nextcloud-apache-ffmpeg
```

2. It should start building the custom repo
3. Once done we need to edit our docker-compose.yml to use that repo so edit it like so.


```
version: '2'

services:
  db:
    image: mariadb:10.6
    restart: always
    command: --transaction-isolation=READ-COMMITTED --log-bin=binlog --binlog-format=ROW
    volumes:
      - C:\Tools\Nextcloud\db:/var/lib/mysql
    environment:
      - MYSQL_ROOT_PASSWORD=SQLROOTPASSWORD
      - MYSQL_PASSWORD=MYSQLPASSOWRD
      - MYSQL_DATABASE=nextcloud
      - MYSQL_USER=nextcloud
  app:
    image: nextcloud-apache-ffmpeg
    restart: always
    ports:
      - 9111:80
    links:
      - db
    volumes:
      - J:/Nextcloud:/data
      - J:/Nextcloud:/var/www/html
    environment:
      - MYSQL_DPASSWORD=MYSQLPASSWORD
      - MYSQL_DATABASE=nextcloud
      - MYSQL_USER=nextcloud
      - MYSQL_HOST=db
  #ONLY REMOVE THE # FOR HWA IF YOU HAVE A GPU AND WANT TO USE MEMORIES APP INSIDE NEXTCLOUD
  go-vod:
    image: radialapps/go-vod
    restart: always
    depends_on:
      - app
#    devices:
#      - /dev/dri:/dev/dri # VA-API (omit for NVENC)
    environment:
      - NEXTCLOUD_HOST=https://NEXTCLOUD.DOMAIN.COM
      - NEXTCLOUD_ALLOW_INSECURE=1 # (self-signed certs or no HTTPS)
    volumes:
      #this is where you want your files stored on nextcloud
      - J:/Nextcloud:/data
      #this is where your configs and all nextcloud system files are stored
      - J:/Nextcloud:/var/www/html      
      #only enable if you have a nvidia 1xxx or later and want to use it to transcode
    deploy:
      resources:
        reservations:
          devices:
          - driver: nvidia
            count: 1
            capabilities: [gpu]```
```

We are only changing this line for others who changed mysql password and other things
From

```
  app:
    image: nextcloud:latest
```

to 

```
  app:
    image: nextcloud-apache-ffmpeg
```

5. Once this is done we can rebuild and docker-compose again by typing `docker compose up -d --force-recreate --remove-orphans`
6. This time we should now have ffmpeg and facial recognition now ready.
7. So go into the Admin Settings and go to Memories then this

![image](https://github.com/DevilsDesigns/Youtube-Docs/assets/35183970/e0957e44-90cf-4d90-8a75-07fb90c5fae8)

8. to find ffmpeg location go to docker find your nextcloud app and click on the 3 dots next to our app and select terminal like so

![image](https://github.com/DevilsDesigns/Youtube-Docs/assets/35183970/fe8e1ca7-4026-467c-b1f9-7478e2bd352a)

9. type 2 commands to give us our ffmpeg and ffprobe binary's

`whereis ffmpeg`


`whereis ffprobe`

10. Copy the path into those empty ffmpeg paths box and ffprobe path box.
11. Once you click out of the box it should update.

#### Installing Facial Recognition
1. Now we need 2 more apps from the app store. So we go to Adminstrative Panel --> Apps ---> Recognize
Adminstrative Panel ---> Apps ---> Preview Generator
2. Once this is done we need to enable recognize inside the Adminstrative Settings ---> Recognize and enable the slider

![image](https://github.com/DevilsDesigns/Youtube-Docs/assets/35183970/c65726de-201a-42ee-befc-b99d67e0997c)


### Tailscale Commands for Exit Node

Taiscale firewall and opening exit node commands

Reference:
https://tailscale.com/kb/1019/subnets/?tab=linux

EXIT Node/Subnet Enable Command

`sudo tailscale up --advertise-routes=192.168.1.0/24 --accept-routes --advertise-exit-node`

Allowing ipv4 through exit node

```
echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
```

#### Extra Advice

I would Recommend You Install Windows Terminal its a good way to have all your VM's, Powershell, and CMD's all in one place

![image](https://user-images.githubusercontent.com/35183970/214385251-1a36a732-f99c-465d-9929-b5802892a7d4.png)

[Windows Terminal Install](https://www.microsoft.com/store/productId/9N0DX20HK701)