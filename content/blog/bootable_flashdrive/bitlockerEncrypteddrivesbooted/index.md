---
title: "Mounting Bitlocker Encrypted Drives to Linux"
#date: xxx
draft: true
showHero: true
heroStyle: "background"
tags: ["linux", "personal development", "projects"]

---

sudo mount -t ntfs3 -o ro,loop /mnt/bitlocker/dislocker-file /mnt/windows 

sudo dislocker -r -V /dev/sdc3 -p -- /mnt/bitlocker  

sudo mount -t ntfs3 -o ro,loop /mnt/bitlocker/dislocker-file /mnt/windows


#rsync -rahv --progress sabil /run/media/amine/OtherStuff/fff

sudo rsync -raHAXv --info=progress2 --bwlimit=10M /mnt/windows/Users/ /run/media/amine/OtherStuff/
    
    sudo dmesg -w
make a sector-level image

---ISO