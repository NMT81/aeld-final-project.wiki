## GOAL
Base on AELD course knowledge, utilize character device driver to implement a proof of concept waiting-list controller.

The controller operates on Buildroot, combines NFC reader and WIFI client, implements a simple web page showing current servicing and waiting user list. Gate will open when there is available slot. NFC card is used to extend the list. Mobile or PC is used to shorten the list.
## Diagram
<img width="2288" height="968" alt="image" src="https://github.com/user-attachments/assets/05234b6f-ee7c-4cb0-a361-322b607539fe" />

## Build system
Buildroot.
## Hardware platform
* Raspberry Pi 3B (integrated WIFI client).
* PN7150 Mikroe Clickboard.
* Red, green LEDs to simulate gates.
## Open source projects
* Refer PN7150 linux driver, application setup guidance from NXP (https://www.nxp.com/docs/en/application-note/AN11758.pdf)
* Refer Raspberry Pi Forum to bring up WIFI device.
## Previous discussions
AELD assignment 4, 5, 6, 7, 8, 9 are all utilized.
## New topics
* WIFI device, connecting to network.
* Web server.
## Sharing
This project isn't part of any course, class.
## Source code organization
* AELD assignment-9 is base source.
* Custom modifications use BR2_EXTERNAL method.

Repository: https://github.com/NMT81/aeld-final-project
## Member
This project is implemented by only NMT81.
## Schedule
[Schedule](../Schedule)
