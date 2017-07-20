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

[[3. Architectural Goals and Constraints|3.-Architectural-Goals-and-Constraints]]  

[[4. Logical View|4.-Logical-View]]  

[[5. Process View|5.-Process-View]]  

[[6. Implementation View|6.-Implementation-View]]  

[[7. User Scenarios|7.-User-Scenarios]]
