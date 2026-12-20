#

## Install

```bash
sudo apt install ipmitool
```

## Commands

1. Turn on Manual Control

```bash
ipmitool -I lanplus -H 10.128.200.176 -U root -P <password> raw 0x30 0x30 0x01 0x00
```

1. Set all fans to 5%

```bash
  ipmitool -I lanplus -H 10.128.200.176 -U root -P <password> raw 0x30 0x30 0x02 0xff 0x05
```
