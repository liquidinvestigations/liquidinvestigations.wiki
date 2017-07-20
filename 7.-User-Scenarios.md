# 7. Scenarios

## Cloud approach (no ARM board)

   * User receives from us (if we're hosting the bundle for their project) or from their own sysadmin (if they choose to host the bundle on their own) the following:
       * url to software bundle instance
       * user \& password ---> invite on email? force the user to change password on first login?

   * Data upload -  Davros (for large data collections/ talk to your sys admin)
   * Search -  Hoover
   * Annotations - Hypothes.is


## ARM board approach

## 7.1. User Scenario A - Journalist working solo in a local network - 1 user, 1 ARM board, 1 SD card, 1 USB Key, 1 HDD
(Out of security reasons he wants the data off the internet and only on his computer; no internet usage here)

***
[[images/User Scenario A - LAN.png]]
***

### 7.1.1. Data Acquisition

#### 7.1.1.1 Journalist receives an encrypted HDD with a large data collection (thousands of pages of pdf and text to go through) from media company/ sys admin.
Pre-req: HDD already configured with Software Bundle (Hoover DB's are already in, Hypothesis, wiki, everything else) -- just plug it in and work = **Project HDD**

#### 7.1.1.2 Journalist receives an un-encrypted HDD with a large data collection (thousands of pages of pdf and text to go through) from media company/ sys admin. Journalist has to configure the software stack himself.
Pre-req: HDD contains only data and should be left unchanged

#### 7.1.1.3. Journalist collects files in a folder on his computer and wants to look through them via the local ARM board software bundle instance

### 7.1.2. Process for 7.1.1.1.  (User receives everything pre-configured)

Sys admin provides journalist with already preconfigured hardware components:   

   * ARM board is already configured (sys admin provides user with user pwd, project name, wifi network/ pwd- to access the board user needs wifi);
   * SD card already contains the Liquid Software bundle and OS
   * Hoover Data index is already created and placed on the HDD
   * HDD is encrypted with LUKS,
   * Encryption key for LUKS on the USB key
   * Other instructions for the user (listing of all passwords, usernames, board name and user manual) --> USB key

Journalist assembles preconfigured components:

   * Insert SD card into the dedicated slot on the ARM board and power it on via a standard computer with a browser
   * Insert encrypted HDD into dedicated slot  on the ARM board
   * Insert USB Key into the dedicated slot  on the ARM board
   * Power ARM board via a standard computer with a browser
   * ARM board will check if all the hardware components are present

Journalist starts investigation:

   * User connects via wifi to ARM board (network name/pwd)
   * Log in with user pwd
   * Search Project HDD  via local ARM hoover
   * Use the Hypothes.is ARM instance to mark findings directly on the data
   * Use DokuWiki ARM instance to write conclusions
   * Chat and Etherpad (collaborative editing) are optional for this use case

### 7.1.3 Process for 7.1.1.2 (User has to configure liquid investigations kit himself)**

Journalist has to configure the software stack himself:

**Configuring the SD Card**

   * Journalist buys an empty SD card
   * Journalist to download the LI software from the homepage - which comprises the OS + Liquid Software Bundle
   * Journalist to download software to copy the SD image onto the SD Card
   * Journalist to Insert SD card into the dedicated slot on the ARM board and power it on via a standard computer with a browser
   * Insert SD card into ARM board and powers up the ARM board

**Setting up the ARM board**

   * User starts the board, connects to the default WiFi user \& password (he finds out the default user \& password from the LI home page :  (access point name: liquid, password:investigations);
   * User to go http://liquid-board.local URL to via wifi to access the board; the board contains a wizard which will ask the user to plug in and configure the software stack
   *  The user is asked to provide their desired user name, a name for the project, and a name for the board
   * The user is asked to provide Project HDD -- he inserts the empty HDD
   * The user is asked to provide USB Key -- he inserts the empty USB Key
   * board restarts, writes login information on the USB key
   * user plugs out USB key and copies the **instructions** from it
   * user plugs USB key back into the board, board restarts
   * user logs into the board using user/password that he finds in the **instructions**

**Importing Data from HDD to Project HDD**

   * user logged into the board
   * user accesses Admin UI (which becomes available only when then board is already configured)
   * user clicks on Data Import from Admin UI, another Wizard pops up asking for the original Data HDD
   * user plugs in original Data HDD, board clones it and processes the data with Hoover (progress bars in the Wizard)

**Starting the investigation**

   * Search Project HDD with local Hoover instance
   * Use the Hypothes.is ARM instance to mark findings directly on the data
   * Use DokuWiki ARM instance to write conclusions
   * Chat and Etherpad (collaborative editing) are optional for this use case
   * Once the investigation is done, the journalist can export his data back on to an external HDD

### 7.1.4. Process for 7.1.1.3 (User collects data on his computer and wants to use the ARM Software to analyze)

(See 7.1.3 - only import part differs)

**Importing Data from Laptop to Project HDD**

   * user logged into the board
   * user accesses Admin UI (which becomes available only when then board is already configured)
   * Open Davros app and drop files from laptop into Davros
   * Davros data will sync with Hoover and will be placed on Project HDD


## 7.2. User Scenario B - War room scenario; same local network; connectivity via LAN cable (High security) or wireless (low security)


***
[[images/User Scenario B - Multi Node - LAN.png]]
***
[[images/User Scenario B - Multi Node - WiFi.png]]
***


### 7.2.1  2+ journalists, 1 ARM board, 1 SD Card, 1 USB Key, 1 HDD with the* *SAME data set - SAME LOCATION**

#### 7.2.1.1. Data Acquisition

##### 7.2.1.1.1. Journalists receive an encrypted HDD with a large data collection (thousands of pages of pdf and text to go through) from media company/ sys admin.

Pre-req: HDD already configured with Software Bundle (Hoover DB's are already in, Hypothesis, wiki, everything else) -- just plug it in and work = **Project HDD**

##### 7.2.1.1.2. Journalists receive an un-encrypted HDD with a large data collection (thousands of pages of pdf and text to go through) from media company/ sys admin. Journalist has to configure the software stack himself.

Pre-req: HDD contains only data and should be left unchanged

##### 7.2.1.1.3. Journalists collect files in a folder on his computer and wants to look through them via the local ARM board software bundle instance

#### 7.2.1.2. Process for 7.2.1.1.1.  (User receives everything pre-configured for him)

Sys admin provides journalists with already preconfigured hardware components:   

   * ARM board is already configured (sys admin provides user with user pwd, project name, wifi network/ pwd- to access the board user needs wifi);
   * User accounts will be created by the sysadmin for all journalists who will use the system
   * SD card already contains the Liquid Software bundle and OS
   * Hoover Data index is already created and placed on the HDD
   * HDD is encrypted with LUKS,
   * Encryption key for LUKS on the USB key
   * Other instructions for the user (listing of all passwords, usernames, board name and user manual) --> USB key

Journalist assembles preconfigured components

   * Insert SD card into the dedicated slot on the ARM board
   * Insert encrypted HDD into dedicated slot on the ARM board
   * Insert USB Key into the dedicated slot on the ARM board
   * Power ARM board via a standard computer with a browser
   * ARM board will boot and check if all the hardware components are present

Journalist starts investigation:

   * Users connect via wifi to ARM board (network name/pwd)
       * NOTE: user has the option to use ethernet cables instead of WiFi for a more secure configuation
   * Users log in with their username/pwd
   * Search Project HDD via local ARM hoover
   * Use the Hypothes.is ARM instance to mark findings directly on the data
   * Use DokuWiki ARM instance to write conclusions
   * Chat and collaborative editing are optional for this use case

#### 7.2.1.3 Process for 7.2.1.1.2 (User has to configure liquid investigations kit himself)

Journalist has to configure the software stack himself:

**Configuring the SD Card**

   * Journalist buys an empty SD card
   * Journalist to download the LI software from the homepage - which comprises the OS + Liquid Software Bundle
   * Journalist to download software to copy the SD image onto the SD Card
   * Journalist to Insert SD card into the dedicated slot on the ARM board
   * Insert SD card into ARM board and powers up the ARM board

**Setting up the ARM board**

   * User starts the board, connects to the default WiFi user \& password (he finds out the default user \& password from the LI home page :  (access point name: liquid, password:investigations);
       * NOTE: user has the option to use ethernet cables instead of WiFi for a more secure configuation
   * User to go \url{http://liquid-board.local} URL to via wifi to access the board; the board contains a wizard which will ask the user to plug in and configure the software stack
   * The user is asked to provide their desired user name, a name for the project, and a name for the board
   * The user is asked to provide Project HDD -- he inserts the empty HDD
   * The user is asked to provide USB Key -- he inserts the empty USB Key
   * board restarts, writes login information on the USB key
   * user plugs out USB key and copies the **instructions** from it
   * uvvlnjgigebfjnggdcgkucvukuvjivdgcutudcrser plugs USB key back into the board, board restarts
   * user logs into the board using user/password that he finds in the **instructions**
   * user creates accounts (via admin gui) for all participating journalists

**Importing Data from HDD to Project HDD**

   * user logged into the board
   * user accesses Admin UI (which becomes available only when then board is already configured)
   * user clicks on Data Import from Admin UI, another Wizard pops up asking for the original Data HDD
   * user plugs in original Data HDD, board clones it and processes the data with Hoover (progress bars in the Wizard)

**Starting the investigation**

   * Search Project HDD with local Hoover instance
   * Use the Hypothes.is ARM instance to mark findings directly on the data
   * Use DokuWiki ARM instance to write conclusions
   * Chat and Etherpad (collaborative editing) are optional for this use case
   * Once the investigation is done, the journalist can export his data back on to an external HDD


### 7.2.4. Process for 7.2.1.1.3 (User collects stuff on his computer and wants to use the ARM Software to analyze)

(See 7.2.1.3 - only import part differs)

**Importing Data from Laptop to Project HDD**

   * user logged into the board
   * user accesses Admin UI (which becomes available only when then board is already configured)
   * Open Davros app and drop files from laptop into Davros
   * Davros data will sync with Hoover and will be placed on Project HDD

### 7.2.2. 2+ journalists , 2+ ARM boards, 2+ SD Cards, 2+ USB Keys, 2+ HDD with DIFFERENT data sets - SAME LOCATION

Each ARM board in this configuration will be configured and loaded with data using the processes defined in 7.2.1. This results in a number of autonomous, usable boards, each with their own data sets and investigation software.  These pre-configured boards will be placed on the same network, either via wifi or via ethernet cables. In case wifi is being used, one board will act as a WiFi access point, and the other boards will be configured as clients of that board.

**Discovery**

   * Once the boards are on the same network, they will 'discover' one another. Each board's home page will show a list of other boards on the network and the services that those boards offer.
   * For security purposes (relating to trustability and DNS poisoning), each node's administrator must explicitly allow access to each of the boards that it discovers.
**Cloning/Sharing of Data**

   * Cloning of leak data between nodes will be supported via the admin UI.
   * No cloning of collaboration data between nodes is to be supported (ie wiki/chat/docs)
   * By agreement, the journalists should choose a 'main collaboration node' on which they access annotations, wiki pages, chat, \&c.

## 7.3. User Scenario C - Virtual war room scenario; multiple nodes in a network via VPN;  - DIFFERENT LOCATIONS

User Scenario C is exactly the same as User Scenario B, but rather than the network connection between the boards happening via WiFi or Ethernet, the boards will be connected via a VPN. All other scenarios are the same as the war-room scenario.

***
[[images/User Scenario C - Multi Node - VPN - WiFi.png]]
***

**Implementation**

   * OpenVPN is to be used as the VPN solution. It is open source, and provides a client and server and an easy method for configuration.
   * The system administrator will need to:
       * Set up one node as the VPN server (NOTE: This node needs to be routable from the public internet)
       * Generate VPN client configuration files for each node that will have access to the virtual network
       * Distribute VPN these client configuration files to each journalist who will access the virtual network
       * Each journalist will place their client configuration file on their USB stick.
       * The Node admin UI will walk the user through the process of connecting to the VPN

**Technical Details**

For VPN SSL certificates, we can use OpenVPN's recommended method: set up keys for the server using easy-rsa. Then, when somebody wants to connect their box to the VPN of liquid node A, they receive a configuration file, that includes the public key for A's OpenVPN server, and auth credentials, say a username+password. They will import these into the admin UI of their liquid node (B), and it will make a VPN connection to A. That solves both authentication problems: B can trust A's public key (it was manually verified), and A can trust B to connect (it generated the auth credentials, which were manually distributed to B).

## 7.4. User Scenario D

[out of scope for Q2]

2+ users, 2+ ARM boards, 2+ SD cards, 2+ USB sticks, 2+ data drives - no master node - federated network (discovery methods still under evaluation).

A group journalists received an archive of data (thousands of pages of pdf and text to go through). They each have the data stored on a data drive, and they each have an ARM board with the data index and running the Hoover search app. Access to the internet is not constant and there isn't a central node to ensure constant communication.
The end goal is to build a federated network (distributed) without a central server, where each node is connected to the various other nodes. These work together but in an asynchronous mode.
