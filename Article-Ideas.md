### Configuration to disable unattended upgrades download and fill the disk
- https://linuxconfig.org/disable-automatic-updates-on-ubuntu-20-04-focal-fossa-linux
- https://wiki.debian.org/UnattendedUpgrades
```
cat /etc/apt/apt.conf.d/20auto-upgrades
APT::Periodic::Update-Package-Lists "0";
APT::Periodic::Download-Upgradeable-Packages "0";
APT::Periodic::Unattended-Upgrade "1";
```

### rng
- https://groups.google.com/g/sci.math/c/6BIYd0cafQo/m/Ucipn_5T_TMJ
- https://en.wikipedia.org/wiki/Multiply-with-carry_pseudorandom_number_generator
- https://en.wikipedia.org/wiki/George_Marsaglia

### Add international display to go-money
USD10.0 $10.0