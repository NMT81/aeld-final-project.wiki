> **Current active Sprint:** Sprint 2 (Dec 19 – Dec 26, 2026)
>
> **Current working task:** Implement web server
>
> **Current working issue (if any):** 
>
> **Project repository:** [Project source](../../Code)

---

## Schedule table

| Sprint | Task | Assigned To | Status | Issue Link | Blockers |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Sprint 1 | Unlink assignment3 repo | `@NMT81` | :green_circle: Done | [#1](https://github.com/NMT81/aeld-final-project/issues/1#issue-6421712152) | None |
| Sprint 1 | Port QEMU Buildroot to RPI3B | `@NMT81` | :green_circle: Done | [#2](https://github.com/NMT81/aeld-final-project/issues/2#issue-6527884915) | None |
| Sprint 1 | Implement red, green LED | `@NMT81` | :green_circle: Done | [#3](https://github.com/NMT81/aeld-final-project/issues/3#issue-6542206838) | None |
| Sprint 1 | Port PN7150 driver | `@NMT81` | :green_circle: Done | [#4](https://github.com/NMT81/aeld-final-project/issues/4#issue-6797996900) | None |
| Sprint 1 | Write NFC ID to aesd-char | `@NMT81` | :green_circle: Done | [#5](https://github.com/NMT81/aeld-final-project/issues/5#issue-7117972981) | None |
| Sprint 2 | Bring up wlan0  | `@NMT81` | :green_circle: Done | [#6](https://github.com/NMT81/aeld-final-project/issues/6#issue-7218821661) | None |
| Sprint 2 | Auto connect to local network  | `@NMT81` | :green_circle: Done | [#7](https://github.com/NMT81/aeld-final-project/issues/7#issue-7219499156) | None |
| Sprint 2 | Implement web server  | `@NMT81` | :yellow_circle: In Progress | None | None |
| Sprint 3 | Implement POC  | `@NMT81` | :white_circle: Todo | None | None |

---

## Sprint 1 issues
### nxp-pn5xx is tested with old kernel version
Can't build the driver. Need to manually fix driver source, then create patch to deploy on the fetched nxp-pn5xx source

See [#4](https://github.com/NMT81/aeld-final-project/issues/4#issue-6797996900) blocker section for more details.
## Sprint 2 issues
### Can't connect to WiFi AP
Already verified SSID, password, wpa_supplicant.conf syntax... the problem is at WiFi access point.

Check issue [#7](https://github.com/NMT81/aeld-final-project/issues/7#issue-7219499156) blocker section for more details.
## Sprint 3 issues
None