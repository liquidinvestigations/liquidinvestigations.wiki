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

[[4. Logical View|4.-Logical-View]]  

[[5. Process View|5.-Process-View]]  

[[6. Implementation View|6.-Implementation-View]]  

[[7. User Scenarios|7.-User-Scenarios]]
