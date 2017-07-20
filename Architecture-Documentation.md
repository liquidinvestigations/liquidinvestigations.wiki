# Liquid Investigations System: Architecture Documentation

## 1. Introduction

### 1.1. Purpose

This document provides a comprehensive architectural overview of the Liquid Investigations system, using a number of different architectural views to depict different aspects of the system. It is intended to capture and convey the significant architectural decisions which have been made on the system.

### 1.2. Scope

This Architecture Documentation provides an architectural overview of the Liquid Investigations system. The [Liquid Investigations](https://liquidinvestigations.org) project is a collaboration between different organizations (whether in code or user scenarios or overall journalistic experience).


   * **The Romanian Center for Investigative Journalism (crji.org)**
   * **Stichting Hypothes.is** - digital annotations technology
   * **EIC.network** - reuniting some of the largest news organizations in Europe
   * **Journalismfund.eu** - promoting in-depth and cross-border research for investigative journalists
   * European Research Area Chair: **Christopher Csikszentmihályi**

### 1.3. Architectural Representation

This document presents the architecture as a series of views, loosely following the [4+1 View Model](https://en.wikipedia.org/wiki/4%2B1\_architectural\_view\_model).


## 2. High Level Description of the Liquid Investigations Project

The Liquid Investigations project ('LI') aims to prototype and test an open source digital toolkit to facilitate inter-organizational investigative collaborations.

When fully developed, the kit will allow for distributed, non-hierarchical data analysis, sharing, annotation, as well as chat. While the software can run on any server, focus will be placed on small and portable (ARM Class) devices, giving network members more distributed and granular control over data management than current systems. The project started February 1st 2017 and will develop over the course of 1 year. At the end of year one journalists should be able to collaborate on an investigation, by using secure micro boards (ARM class devices). The goal is to provide investigative journalists with a secure and integrated environment to enable distributed, liquid collaboration on journalistic projects.


### 2.1. The Cloud Approach

We will bundle functionalities such as search, annotation, chat and file-sharing, pad, and offer them as a ready-to-use hosted web platform. The bundle is useful for small teams with limited resources. Each team has a separate environment in which their data is protected. We don’t want to re-invent the wheel, so we are analyzing existing software candidates for our freely licensed smart bundle. 


### 2.2. The Federated Hardware Approach

We want to equip journalists with an end product: a small and portable (ARM Class) device - to be used over an air-gapped secure network. We are utilizing more or less the same software stack on the cloud solution as well as on ARM Class solution.

## 3. Architectural Goals and Constraints

There are some key requirements and system constraints that have a significant bearing on the architecture. These are outlined in the following sections.


### 3.1 Hardware Constraints

The Liquid Investigations Software Stack must work on two kinds of platforms:

   * a mid-range server with a x86\_64 CPU
   * an ARM Class microboard with a ARM64

All platforms must support a Debian-based Operating System (either Debian 8.7 or Ubuntu 16.04 LTS).

The ARM Class microboard must be purchasable on the market for less than $50 each.
The ARM Class microboard must have at least 2GB RAM and must support SD Card storage of at least Class 10 speed and 16GB storage capability.

The ARM Class microboard must have a low power profile to be used on the field. It must support portable batteries or a laptop as its power source.

### 3.2 Software Constraints

The components of the software stack must be Free \& Open Source Software, and their license must be compatible with the MIT Software License. All the software components must run both on ARM64 and on x86\_64 architectures, under a modern Debian-based Operating System. 


Also, considering the hardware constraints stated at section 3.1, all software components must:

   * work on the x86\_64 and ARM64 architectures natively
   * not require any virtualization, but support containerization
   * work on Ubuntu Linux 16.04 LTS and Debian 8.7, in productive use at least harden debian is suggested
   * not require Internet connectivity (must work offline without problems, given obvious constraints) optimized for using search and annotate according to w3c standard (so not necessarly the full hypothesis cloud stack, but something that can store hypothesis datas locally and push after reconnecting in the orginal hypothesis database) 
   * not automatically send error reports or any other data to third parties
   * have its logging capabilities configurable

In addition, all the software components, together with the operating system, at the same time must:

   * work with 2GB of RAM
   * require at most 16GB of disk space

### 3.3 User Interaction Constraints

The End User is a non-technical person involved in Data Journalism. The Liquid Investigations prototype aims to be used by an End User that is non-technical, but familiar with popular Internet Technologies (e.g. Google Search for searching documents, Google Docs for collaborative editing, various Chat services and editing Wikipedia).

The End User is capable of reading and understanding user-facing documentation and of correctly following the instructions that documentation provides.

The End User should be able to assemble, configure, administer and use the Liquid Investigations Prototype on an ARM Class microboard on their own, using only the documentation provided by the project.

Thus, the user interaction must be simple and all processes involved must behave in a linear, step-by-step fashion.


### 3.4 Security Constraints

The Federated Approach should support optional encryption of all the user data and user activity logs. The encryption keys will be stored on external USB Drive or crypto-card devices that can be stored separately when the device is not in use.


## 4. Logical View

The logical view is concerned with the functionality that the system provides to the End User.
This section outlines what users can and can not do with the Liquid Investigations System. It also describes without technical details how the system what provide its services to the End User.

The following sections describe the functionality provided by the Software Components that the End User interfaces with.


### 4.1 Unified Authentication System and Single Sign-On

The Unified Authentication System will store login information for all the users. The users will be able to log in to all the provided services (described in the following sections) using a single account name and password.

The Single Sign-On component will be implemented for some supported services and will reduce the amount of times users have to log in. A user logs in with a single ID and password in once service to gain access to all the services in a seamless fashion.

All users of the Liquid Investigations prototype will need to be authenticated to use its services. Guest or visitor accounts will not be supported.


### 4.2 User Management

There are two types of user accounts in the Liquid Investigation system: user accounts and administrator accounts.

Administrator accounts have access to the User Management web interface. The administrators will be End Users without technical knowledge. The administrators will be able to use the User Management interface for the following:

   * adding users
   * removing users
   * modifying login information for the users
   * promoting users to administrators
   * demoting administrators to users

There will be no fine-grained access control in a single instance of the Liquid Investigations prototype: all users will have access to all the data hosted on the instance (with the exception of private chat conversations).


### 4.3 Search Tool

The Search Tool component provides the End User with the capability of searching through large collections of documents using search queries. The Search Tool should be able to process various file types including PDF files, Word documents and spreadsheets, as well as email collections. 

The user should be able to manually upload documents via web interface. In the Federated Approach, the End User should be able to plug in an external storage drive to be imported into the Search Tool. The external storage drive must not be modified in any way during the import operation.


### 4.4 Chat

The Chat service provides users with real-time text-based communication.
soutThe Chat service will not provide audio or video communication.sout

The Chat traffic will be separated into Chat Rooms. Any user will be able to join any chat room.
The users will be able to have private conversations with any other user. Those conversations will be the only content not available to other users.


### 4.5 Wiki

The Wiki service provides users with the ability to create, edit and manage Wiki-style content.
The Wiki pages created by any user can be viewed, edited and deleted by any other user.


### 4.6 Annotations

The Annotations service provides users with the ability to annotate content on web pages both across the Liquid Investigation services (e.g. internal Wiki pages and document pages from the Search Tool) and across the Internet.


## 5. Process View

The process view deals with the dynamic aspects of the system.
This section will explain how the Software Components interact with one another and with the End User.

The section is organized in the processes that the End User will be involved in. This section is only concerned with The Federated Hardware Approach, because in the Cloud Approach the End User is not concerned with the administration of any part of the system.


### 5.1 The Initial Configuration Process

This section describes from a user perspective how the initial configuration takes place, immediately after powering the board. It describes how the user will connect to the board and how the initial configuration takes place.

This phase is skipped if the board comes with a **Working HDD** and **USB Key.**

The starting point is the following: the End User has a microboard, one external USB hard-drive, one USB thumb drive, and one MicroSD card with the Liquid Investigations software stack written on it.

The User inserts the MicroSD card into the dedicated slot on the microboard and powers it on. The board will boot and check if the Working HDD and/or USB Key are present. As this is the initial setup and they are not present, the board enters the initial data gathering phase.

#### 5.1.1 Initial Data Gathering Phase

The board enables its Wi-Fi card as an Access Point, creating a Wi-Fi network in which it serves as router. This Wi-Fi network has a known name and password (access point name: **liquid**, password: **investigations**) and is used for bootstrapping the setup.

At the same time, the board is set up to automatically connect to any Ethernet networks it finds, so the User can connect an Ethernet cable from the board to a router, making it accessible from LAN.

In both the given situations, the board will be accessible through the \url{http://liquid-board.local} URL.

After the initial connection, the user is asked to provide their desired user name, a name for the project, and a name for the board.

The user is asked if they want to enable encryption for the **Working HDD**.

The user is then asked to plug in the** Working HDD**. The user is warned that the HDD they plug in will be erased, and the data on it will not remain available. When the system detects that a USB device with at least **64GB** has been plugged in, the "Next" button will become available. When the user hits the "Next" button, the system remembers what device represents the **Working HDD** it will use for the project.

The user is then asked to plug in the **USB Key**. The user is warned that the device they plug in will be erased, and the data on it will not remain available. When the system detects that a USB device with at least **1GB** has been plugged in, the "Next" button will become available.

The user is asked whether to finalize the initial configuration. They are reminded a final time that all the data on the devices that have been plugged in will be lost. They confirm, and the board configures the devices as follows:

   * formats the USB Key with FAT
   * creates two keys for LUKS: one is a backup recovery key, and the other is the default decryption key
   * generates a APN and random password for the WiFi network it creates
   * creates a single ext4 partition on the Working HDD and mounts it on /var
   * runs the initialize.d scripts
   * writes the default decryption key on the USB stick
   * writes a static HTML page that the user will retrieve
   * reboots

After the reboot, the board will start in its fully functional mode. No data will be present on the board, but all the services are available.

The Administrator that configured the board can connect using Ethernet or WiFi (using the credentials given by the board) and can log in using the password given by the board.


### 5.2 The Data Import Process

This section describes from a user perspective how the system imports data from an external storage device.

The board Administrator (a End User) will use the Admin UI to start the Data Import process.
The Data Import menu will be available only when the board has a configured** USB Key **and** Working HDD **(with or without any data on it).

The Administrator will be guided in a step-by-step fashion to:

   * plug in the external storage device they wish to import
   * confirm that the system has detected the correct device
   * name the collection that will be created from the data on the device
   * confirm the data import

After the user provides the disk, it will be mounted as read-only. 
Firstly, all the files on the drive will be Hoover will be used to create a collection named by the user, using the data on the HDD.

### 5.3 The Data Export Process

This section describes from a user perspective how the data created with the Liquid Investigations Software Stack can be exported to be used in conjunction with other software.

This section is concerned only with the Federated Hardware Approach.

The user accesses the Admin UI and asks for a data export.
The user will be asked to plug in an external hard drive to export the data to.
The user will be asked to confirm that the system detected the correct hard drive.

The system will format the inserted hard drive as FAT32.  The hard drive will not be encrypted.
The following documents will be copied to the hard drive:

   * documents imported into Hoover
   * documents uploaded in Davros
   * wiki pages
   * pads from etherpad
   * hypothes.is annotations
   * all chat conversations

After the export process has finished, the user will be asked to unplug the hard drive.

### 5.4 The System Update Process

This section describes how the End User will update their device, along with the potential migration steps that the system will take after the upgrade.

In the Cloud Approach, updating the system means the webmaster will have to fetch the latest release of the ansible setup \url{https://github.com/liquidinvestigations/setup} and re-run the ansible playbook.

In the Federated Hardware approach, the End User will be responsible to update the software stack.
The End User will be guided to:

   * shut down the board from the admin ui
   * remove the power supply from the board
   * eject the SD card
   * overwrite the SD card with the new system image version
   * insert the SD card
   * connect the board to the power supply

The board will detect the upgrade on the first startup (because the system version saved on **Working HDD** differs) and will migrate all data present on the **Working HDD**.


## 6. Implementation View

The implementation view illustrates a system from a programmer's perspective and is concerned with software development and management.


### 6.1 The User-Oriented Software Stack

This section describes the software components that the End User interacts with.
Technical details about setting up these software components are not in the scope of this document.

#### 6.1.1 Search Tool: Hoover

Hoover is a search tool for large collections of documents. It glues together proven open-source technologies like elasticsearch and Apache Tika to aid the work of investigative journalists.

The Hoover stack is comprised on two components written in the Django framework: search and snoop.

The Hoover stack has the following dependencies:

   * python 3.5+
   * elasticsearch 2.x server
   * 2 x postgresql databases
   * Apache Tika 1.14.x server
   * writeable log directory
   * several tools and libraries

Only the search component needs an open http(s) port which the user connects to. It supports and external OAuth2 backend that is used with the Liquid Investigations software stack.

#### 6.1.2 Chat: Rocket.Chat

Rocket.Chat is to be deployed without Docker. It requires Node.js, MongoDB, curl and imagemagick as the only dependencies. Rocket.Chat requires an open HTTP port for communicating with the user.

#### 6.1.3 Wiki: DokuWiki

DokuWiki is a simple to use and highly versatile Open Source wiki software that doesn't require a database. Instead, all the wiki pages are stored as files on disk. Also, it has several functionalities such as full text search and namespaces.

In the intermediate phase of development, DokuWiki will be used without OAuth2, and the users are stored in a file database that has a simple format.

DokuWiki only needs a working PHP installation to work. It is extendable through plugins. The OAuth2 plugin \url{https://www.dokuwiki.org/plugin:oauth?s}[]=oauth2 is used for the Liquid Investigations software stack.

#### 6.1.4 File storage and sharing: Davros

Davros is a file storage and sharing service built as an Sandstorm app. The Liquid Investigations project cannot use Sandstorm as a platform, as it does not support the ARM64 architecture, but only uses Davros as a standalone component of the system. Davros does not require a database, as it only uses the filesystem for storage.

The Davros service will have an OAuth2 wrapper implemented for the Liquid Investigations software stack.

All authorised users will have access to all the documents in the Davros instance. No access control will be implemented.

\url{https://github.com/mnutt/davros}

\url{http://sentre.de:6080/grain/D8Dx2H6bf4DWFkMwjhET2a/software/file-explorers-compared}


#### 6.1.5 Collaborative editing: Etherpad

Etherpad is a web-based collaborative real-time editor, allowing authors to simultaneously edit a text document, and see all of the participants' edits in real-time, with the ability to display each author's text in their own color.

Each document, or "pad", will be accessible with a separate URL, if the user is logged in. No access control is implemented; all users that have logged in can create, edit and remove pads from the system.

Etherpad depends on Node.js and does not need any databases. A wrapper around Etherpad will be implemented for OAuth2 authorization using Liquid-Core as the backend.


#### 6.1.6 Digital annotations: Hypothes.is

Hypothesis is a service for annotating web pages. It is possible to annotate a fragment of text or the entire page. There is support for annotating PDF documents by loading them in a modified PDF.js viewer.

The software is open source and can be self-hosted. It comes with a Docker configuration, but for the microboards, it is deployed as a Python app directly in the host OS. It requires PostgreSQL and Elasticsearch v1.

Hypothesis has its own user system. There is ongoing work to support social authentication, based on OAuth2. There is also support for 3rd party accounts, in separate namespaces, but 3rd party accounts can only create/view annotations, they have no access to the mail Hypothesis webapp pages. Finally, it's possible to set up an HTTP reverse proxy, that injects a header in the request before it's sent to Hypothesis, which specifies the currently logged-in user. For the Liquid bundle, the initial integration for Q1 is to synchronize the user database with the Liquid users app. Later we can implement single-sign-on using a reverse proxy to set the current-user header.

In order to annotate a web page, the Hypothesis client is loaded as a javascript embed, which loads an iframe with the annotations UI. The iframe's URL is hardcoded in the client app. For the Liquid bundle, the iframe must be loaded from our own Hypothesis server, so we provide a custom build of the client app.


#### 6.1.7 Single Sign On and User Management: Liquid-Core

The liquid-core app serves as the central user database in the bundle. It's a Django app with django-oauth-toolkit which acts as an OAuth2 provider. The users are stored as plain Django users, and they can be managed via Django's admin pages.


### 6.2 Other Software Components

These software components are needed both in the **Cloud Approach** and in the **Federated Hardware Approach**. The End User does not interact with these software components directly, but they are required by other software components.


#### 6.2.1 Search Engine: elasticsearch

The Liquid Investigations software stack depends on two versions of elasticsearch: 1.x for Hypothes.is, and 2.x for Hoover.

These two servers will run concurrently on the same machine on different ports. The servers do not need an external port to be available.


#### 6.2.2 HTTP Web Server: Nginx

Nginx is used as a reverse http proxy between all of the services available through HTTP (Hoover, Hypothes.is, Etherpad, Davros, DokuWiki and Liquid Core).


#### 6.2.3 User Authentication Scheme: OAuth2

OAuth 2 is an authorization framework that enables applications to obtain limited access to user accounts on an HTTP service. It works by delegating user authentication to the service that hosts the user account, and authorizing third-party applications to access the user account.

In the Liquid Investigations software stack, all the user-oriented services (except Hypothes.is) will be registered as third-party applications. The Liquid-Core component will serve as an OAuth2 backend and login page.

Hypothes.is does not support OAuth2 as a authorization backend, and thus will not be usable with Single Sign-On.

### 6.3 The ARM-class board Management Software Stack

These software components are needed in the **Federated Hardware Approach**, on ARM-Class boards. They will provide additional functionality related to:

   * User Communication (through a WiFi Hotspot or LAN)
   * Network Discovery (to other ARM-Class boards and/or a central authority)
   * Data Management
       * data import from a USB drive / stick
       * HDD encryption
       * replication of data (cloning data for other boards)
       * export of data for use without the Liquid Investigations software stack

#### 6.3.1 Operating System: Ubuntu 16.04 LTS

The Ubuntu 16.04 LTS operating system has been chosen because it has the following advantages:

   * it's a Long Term Support variant of the operating system
   * it's the most up to date version of the Ubuntu OS at the time of writing
   * it's the only Linux officially supported by HardKernel, the company that manufactures Odroid-C2
   * it's supported by all other major ARM64 microboard manufacturers

#### 6.3.2 mDNS: avahi-daemon

The Avahi mDNS/DNS-SD daemon implements Apple's Zeroconf architecture (also known as "Rendezvous" or "Bonjour"). The daemon registers local IP addresses and static services using mDNS/DNS-SD and provides two IPC APIs for local programs to make use of the mDNS record cache the avahi-daemon maintains.

The daemon is used on the boards to make them available through the **appname.boardname.local** scheme.

This service will be used as a fallback if the board's DNS server is not available for use (e.g. it has not been set up in the router).


#### 6.3.3 DNS: dnsmasq

Dnsmasq is a lightweight DNS + DHCP server. It's configured to allocate IP addresses to computers connecting to the board via WiFi or Ethernet cable. It also serves as DNS server for the *.liquid domain (pointing to the board's IP address), and proxies all other requests to upstream DNS servers, if an Internet connection is available.


#### 6.3.4 Hotspot \& Access Point Management: hostapd

Hostapd (Host access point daemon) is a user space software access point capable of turning normal network interface cards into access points and authentication servers.

This daemon is used to configure an external WiFi card in access point mode, so the user can connect to the board through WiFi, without the need for an ethernet connection.


#### 6.3.5 Routing and Networking

The ARM board creates a virtual bridge network interface for computers connecting to the board. The WiFi hotspot interface is part of this bridge. In the current implementation, the Ethernet interface expects a DHCP server on the network, and it acts as a connection to the Internet. In the future it's envisioned that the Ethernet interface can be part of the same bridge, to serve as a secure method of connecting to the board, which is not vulnerable to WiFi snooping.


#### 6.3.6 SD Card Image Setup: Ansible

Ansible is used for setting up new systems with the Liquid Investigations Software Stack.

All the packages, configurations and commands required to get a working system are installed using Ansible confiurations.

In the Cloud Approach, Ansible installs everything in one pass. After the installation is completed, the server will have to restart and all the required services will be installed and configured.

In the Federated Hardware Approach, Ansible is used in a chroot environment to create the read-only image that can be written on an SD card. This setup requires a working image for the ARM microboard that is being used.

This is a two-step setup: first, Ansible is used to install all the packages and configurations on the image that will be mounted as read-only on the board. All the tasks that require write-enabled storage (creating databases, elasticsearch indexes and log directories) will be run during the initial configuration of a project (using a series of bash scripts).


#### 6.3.7 Data Encryption: LUKS

LUKS is the standard for Linux hard disk encryption. If disk encryption is enabled when setting up the **Working HDD**, the keys for the disk will be created by LUKS.

At boot time, when the **Working HDD** is checked, it will be unlocked with LUKS if the USB Key is present and has the appropriate key.

Different keys will be created for each **Working HDD**. 

### 6.4 Hardware Implementation

This section is concerned with the hardware components required in the **Federated Hardware Approach **and how they interact with the Software Stack.


#### 6.4.1 The ARM-class board: Khadas VIM

The Khadas VIM is a ARM 64-bit quad-core single board computer.
The board the supported platform for the Liquid Investigations Federated Hardware Approach.

Important tech specifications:

   * ARM Cortex-A53: 64bit, quad-core
   * 2 GB DDR3 SDRAM
   * UHS-1 SDR50 MicroSD Card slot
   * eMMC5.0 8GB/16GB
   * 2 x USB 2.0 Host, 1 x USB-C OTG
   * Ubuntu 16.04 LTS
\url{http://sentre.de:6080/grain/D8Dx2H6bf4DWFkMwjhET2a/hardware/board\_comparison\_chart}

#### 6.4.2 SD Card for the ARM-class board

The SD Card must have a capacity of at least 16GB and must be rated at least UHS Class 1.
The card contains the Ubuntu 16.04 LTS for arm64 Operating System and a version of the Liquid Investigations Software Stack.

The card will be mounted read only by the system, so its payload will never change.

The OS + Software Stack combination will be provided to End Users as a **liquid-system-image.img** file that can be written to the SD Card. The **liquid-system-image.img** files are versioned and updated across planned releases.


#### 6.4.3 Configuration USB Key

The USB Key is a small USB drive that has at least 1GB storage space.

Initially, the board first uses the USB Key to communicate its configuration, passwords and recovery keys to the End User in a safe and reliable way. After the initial setup, the board will store only the default decryption key on the USB Key, and thus will be needed to mount the **Working HDD** that is encrypted with LUKS.


#### 6.4.4 Working HDD for storage of Project Data

All the data is stored on an encrypted external HDD named the **Working HDD**.

This HDD will be managed exclusively by the ARM microboard.
This HDD will contain:

   * databases for all the services
   * elasticsearch indexes
   * modified configuration files
   * temporary data and caches
This HDD should be large enough to store all of the indexable datasets, plus wiki and shared content, plus 3Gb for any transient run-time data (logs, tmpfiles, \&c.)

#### 6.4.5 Link between USB Key and Working HDD

The USB Key and Working HDD are required for normal system usage. The board will not be able to load the data on the Working HDD without the decryption key that is stored on the USB Key. Also, the board will have no data to load if no Working HDD is connected to it.


## 7. Scenarios

### Cloud approach (no ARM board)

   * User receives from us (if we're hosting the bundle for their project) or from their own sysadmin (if they choose to host the bundle on their own) the following:
       * url to software bundle instance
       * user \& password ---> invite on email? force the user to change password on first login? 

   * Data upload -  Davros (for large data collections/ talk to your sys admin)
   * Search -  Hoover
   * Annotations - Hypothes.is 


### ARM board approach

### 7.1. User Scenario A - Journalist working solo in a local network - 1 user, 1 ARM board, 1 SD card, 1 USB Key, 1 HDD
(Out of security reasons he wants the data off the internet and only on his computer; no internet usage here)

***
[[images/User Scenario A - LAN.png]]
***

#### 7.1.1. Data Acquisition

##### 7.1.1.1 Journalist receives an encrypted HDD with a large data collection (thousands of pages of pdf and text to go through) from media company/ sys admin. 
Pre-req: HDD already configured with Software Bundle (Hoover DB's are already in, Hypothesis, wiki, everything else) -- just plug it in and work = **Project HDD**

##### 7.1.1.2 Journalist receives an un-encrypted HDD with a large data collection (thousands of pages of pdf and text to go through) from media company/ sys admin. Journalist has to configure the software stack himself.
Pre-req: HDD contains only data and should be left unchanged

##### 7.1.1.3. Journalist collects files in a folder on his computer and wants to look through them via the local ARM board software bundle instance

#### 7.1.2. Process for 7.1.1.1.  (User receives everything pre-configured)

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

#### 7.1.3 Process for 7.1.1.2 (User has to configure liquid investigations kit himself)**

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

#### 7.1.4. Process for 7.1.1.3 (User collects data on his computer and wants to use the ARM Software to analyze)

(See 7.1.3 - only import part differs)

**Importing Data from Laptop to Project HDD**

   * user logged into the board
   * user accesses Admin UI (which becomes available only when then board is already configured)
   * Open Davros app and drop files from laptop into Davros
   * Davros data will sync with Hoover and will be placed on Project HDD


### 7.2. User Scenario B - War room scenario; same local network; connectivity via LAN cable (High security) or wireless (low security)


***
[[images/User Scenario B - Multi Node - LAN.png]]
***
[[images/User Scenario B - Multi Node - WiFi.png]]
***


#### 7.2.1  2+ journalists, 1 ARM board, 1 SD Card, 1 USB Key, 1 HDD with the* *SAME data set - SAME LOCATION**

##### 7.2.1.1. Data Acquisition

###### 7.2.1.1.1. Journalists receive an encrypted HDD with a large data collection (thousands of pages of pdf and text to go through) from media company/ sys admin.

Pre-req: HDD already configured with Software Bundle (Hoover DB's are already in, Hypothesis, wiki, everything else) -- just plug it in and work = **Project HDD**

###### 7.2.1.1.2. Journalists receive an un-encrypted HDD with a large data collection (thousands of pages of pdf and text to go through) from media company/ sys admin. Journalist has to configure the software stack himself.

Pre-req: HDD contains only data and should be left unchanged

###### 7.2.1.1.3. Journalists collect files in a folder on his computer and wants to look through them via the local ARM board software bundle instance

##### 7.2.1.2. Process for 7.2.1.1.1.  (User receives everything pre-configured for him)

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

##### 7.2.1.3 Process for 7.2.1.1.2 (User has to configure liquid investigations kit himself)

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


#### 7.2.4. Process for 7.2.1.1.3 (User collects stuff on his computer and wants to use the ARM Software to analyze)

(See 7.2.1.3 - only import part differs)

**Importing Data from Laptop to Project HDD**

   * user logged into the board
   * user accesses Admin UI (which becomes available only when then board is already configured)
   * Open Davros app and drop files from laptop into Davros
   * Davros data will sync with Hoover and will be placed on Project HDD

#### 7.2.2. 2+ journalists , 2+ ARM boards, 2+ SD Cards, 2+ USB Keys, 2+ HDD with DIFFERENT data sets - SAME LOCATION

Each ARM board in this configuration will be configured and loaded with data using the processes defined in 7.2.1. This results in a number of autonomous, usable boards, each with their own data sets and investigation software.  These pre-configured boards will be placed on the same network, either via wifi or via ethernet cables. In case wifi is being used, one board will act as a WiFi access point, and the other boards will be configured as clients of that board.

**Discovery**

   * Once the boards are on the same network, they will 'discover' one another. Each board's home page will show a list of other boards on the network and the services that those boards offer.
   * For security purposes (relating to trustability and DNS poisoning), each node's administrator must explicitly allow access to each of the boards that it discovers.
**Cloning/Sharing of Data**

   * Cloning of leak data between nodes will be supported via the admin UI.
   * No cloning of collaboration data between nodes is to be supported (ie wiki/chat/docs)
   * By agreement, the journalists should choose a 'main collaboration node' on which they access annotations, wiki pages, chat, \&c.

### 7.3. User Scenario C - Virtual war room scenario; multiple nodes in a network via VPN;  - DIFFERENT LOCATIONS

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

### 7.4. User Scenario D

[out of scope for Q2]

2+ users, 2+ ARM boards, 2+ SD cards, 2+ USB sticks, 2+ data drives - no master node - federated network (discovery methods still under evaluation).

A group journalists received an archive of data (thousands of pages of pdf and text to go through). They each have the data stored on a data drive, and they each have an ARM board with the data index and running the Hoover search app. Access to the internet is not constant and there isn't a central node to ensure constant communication.
The end goal is to build a federated network (distributed) without a central server, where each node is connected to the various other nodes. These work together but in an asynchronous mode.