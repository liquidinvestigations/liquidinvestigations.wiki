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


[[6. Implementation View|6.-Implementation-View]]  

[[7. User Scenarios|7.-User-Scenarios]]
