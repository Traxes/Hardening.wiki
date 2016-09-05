# Table of Content

1. [Introduction](#introduction)
1. [Authentication](#authentication)
 1. [Disable Auto-login](#disable-auto-login)
 1. [Enable Single User Mode Authentication](#enable-single-user-mode-authentication)

[//]: # (TOC to be automatically generated. Requirement: Multi level as sketched above)

Beispieltext mit Referenz auf [Referenz nummer](#3)

# Introduction

As no official hardening guide for Apple’s OS X Mountain Lion is
available yet, ERNW has compiled the most relevant settings into this
checklist. While there is a significant amount of controls that can be
applied, this document is supposed to provide a solid base of hardening
measures. Settings which might have severe impact on the functionality
of the operating system and need a lot of further testing are not part
of this checklist.

We have marked each recommended setting in this checklist either with
“mandatory” or “optional” to make a clear statement, which setting is a
MUST (mandatory) or a SHOULD (optional) from our point of view.
“Optional” also means that we recommend to apply this setting, but there
may be required functionality on the system that will become unavailable
once the setting is applied.

# Authentication

## Disable Auto-login

Description of the control.

---

* Implementation step 1 → click here → then there
* Implementation step 2
> command for copy & paste

---

> __!__ Note about potential side effect or warning



## Disable Unauthorized Administrative Access for Sessions Locked Through Screensaver

Disable access with locked screen.

---
* In /etc/authorization edit the section system.login.screensaver as follows:
```                                                                         
  <key>system.login.screensaver</key>                                                                                                                 
  <dict>                                                                                                                                                      

  Configuration file sample                                                                                                                                           
 </dict>   
```                           

---

[3]: Zitat von Einstein… etc

# System Security

## Automatically Lock Login Keychain

---

* Refer to the following screenshot:
![conf_screenshot_1](resources/01.png)

---

# Apendix: List of Services

The following table lists service files and the corresponding
functionality that should be disabled/must not be enabled unless
required.

Example for table:

| **Filename**  | **Functionality** |
| ------------- |:-------------:|
|  ftp.plist    | FTP           |
| smbd.plist    | SMB|
|  org.apache.httpd.plist| HTTP Server|
| eppc.plist                  |                   Remote Apple Events|
| com.apple.xgridagentd.plist    |                Xgrid|
| com.apple.xgridcontrollerd.plist|               Xgrid|
| com.apple.InternetSharing.plist |               Iternet Sharing|
| com.apple.dashboard.advisory.fetch.plist  |     Dashboard Auto-Update|
| com.apple.UserNotificationCenter.plist      |   User notifications|
| com.apple.RemoteDesktop.PrivilegeProxy.plist|   ARD|
| com.apple.RemoteDesktop.plist               |   ARD|
| com.apple.IIDCAssistant.plist                |  iSight|
| com.apple.blued.plist                         | Bluetooth|
| com.apple.RemoteUI.plist                      | Remote Control|



1. In combination with the previous line, this option does not have any effect, yet we recommended it in case timestamp\_timeout will be changed.
2. This setting only enables automatic updates for the system and system software. Updates for 3rd party software must be installed manually/in another way.

Example for in-line html:

<a name="3">3</a>: While IPv6 is not in use in many environments yet, we basically
    recommend to gather operational and security requirements for future
    deployments:\
    http://blog.ipspace.net/2013/05/the-dangers-of-ignoring-ipv6.html





