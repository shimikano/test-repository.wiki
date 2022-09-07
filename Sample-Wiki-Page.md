## MDADM Setup

Install MDADM and create the RAID device `/dev/md/sample-array`, using the disks `/dev/disk/by-id/id-1-part1` and `/dev/disk/by-id/id-2-part1`:

```bash
$ sudo apt-get install mdadm # postfix: cf. other guide

$ sudo mdadm --verbose --create /dev/md/sample-array --level=raid10 --raid-devices=2 --layout f2 /dev/disk/by-id/id-1-part1 /dev/disk/by-id/id-2-part1
```
