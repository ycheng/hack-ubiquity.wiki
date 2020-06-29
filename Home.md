Welcome to the hack-ubiquity wiki!


Somerville image, kernel parameter `automatic-ubiquity' is used in phase1 and phase2
* check /cdrom/factory/common.cfg

Focal:
* /lib/systemd/system/ubiquity.service
* Before=display-manager.service plymount-quit.service
* ExecStart=/usr/share/ubiquity/start-ubiquity-dm
* WantedBy=graphical.target

/usr/share/ubiquity/start-ubiquity-dm
* ubiquity-dm vt1 :0 ubuntu /usr/bin/ubiquity ...

/usr/bin/ubiquity-dm (python script)
* try to run X with driver in main/fbdev/vesa
* and then run ubiquity in X


Q: how ubiquity know it's stage 1 or stage 2.


Q: how about oobe and first boot?
* oobe run oem-confg-wrapper
* oem-config-wrapper will remove file "/var/lib/oem-config/run". Could be the key.