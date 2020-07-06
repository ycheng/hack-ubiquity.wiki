Welcome to the hack-ubiquity wiki!

TODO:
* give maas image a test.
* how maas image set graphic mode as default?
* how Somerville set secure boot after OOBE?
* if Somerville don't put nosb in /cdrom, will secure boot been set?

Q: how about oobe is configured vs general boot?
* General boot: graphic.target
* oem-config mode (or OOBE mode) is set by command "/usr/sbin/oem-config-prepare", and it will
  * check file and decide which frontend to use
  * do some cleanup, like rm /home/oem/.ssh/known_hosts
  * enable oem-config.service and oem-config.target
  * set-default oem-config.target, so will run one-config on next boot.
* oobe run oem-config-firestboot and will run oem-confg-wrapper
* oem-config-wrapper will remove file "/var/lib/oem-config/run"
* for dell-recovery, it's call by /usr/share/dell/scripts/non-negotiable/05-enable-oem-config.sh

OOBE mode:
* oem-config-firstboot
  * run oem-config-wrapper
  * systemdctl set-target graphic.target
  * remove account "oem", etc.
* automatic installation:
  * /etc/init/oem-config.conf: check kernel parameter if "automatic-oem-config" exists.
  * if it exists, add --automatic parameter to oem-config-firstboot command (and passed on)
  * then the oem-config/ubiquity will run in automatic mode.
  * dell-eula and dell-recovery need hack to run in automatic mode.

Q: how ubiquity knows it's stage 1 or stage 2.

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
