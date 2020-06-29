Welcome to the hack-ubiquity wiki!


Somerville image, kernel parameter `automatic-ubiquity' is used in phase1 and phase2
* check /cdrom/factory/common.cfg

Focal:
* /lib/systemd/system/ubiquity.service
* Before=display-manager.service plymount-quit.service
* ExecStart=/usr/share/ubiquity/start-ubiquity-dm
* WantedBy=graphical.target

Q: how ubiquity know it's stage 1 or stage 2.


Q: how about oobe and first boot?