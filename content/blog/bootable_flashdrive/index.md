---
title: "Creating bootable Flash Drives"
date: 2026-12-26
draft: false
showHero: true
heroStyle: "background"
tags: ["linux", "personal development", "projects"]
summary: "learned a new Linux utility, and then discovered the original problem was just a configuration setting."

---

I wanted to try out a new Linux flavour over the weekend, so I went to my PC running Manjaro and ran a simple command to look for my favourite OS flasher, [BalenaEtcher](https://etcher.io/).

I went to their website hoping for better results, but I was devastated. I could only find ZIP downloads, which I didn't want to deal with! 
![pamac search results](package_repository_results.png)

**Note** if your reading this thinking I am dumb, please read the [In Conclusion](#in-conclusion) section.

Almost feeling defeated, I decided to ask myself: How hard could it be to just do it myself? There has to be a native Linux CLI tool for writing ISOs to USB drives.

After some research, I found the `dd` utility here [Man7](https://man7.org/linux/man-pages/man1/dd.1.html).

This is how I did it. 

### Step 1: Setup and Verification

Firstly identified the flash drive you to make bootable with:
```
lsblk -o NAME,SIZE,MODEL,TRAN,FSUSED,FSSIZE
```
It is worth noting I have an alias for this on my computer that adds the additional information, but the standard `lsblk` command will do for this case.

Identify the drive you would be using. 

I like to also double check with `fdisk -l` not a necessary step but it helps me make sure I am modifying the right device.

Nextly unmount the drive you should have identified the one from the previous steps. If you have multiple partitions on the same drive you will have to unmount all of them. You do not want the computer to be interacting with the devices filesystem right now. 

```
sudo umount <partition>
```

### Step 2: The Format 

Now the funpart we can use the `dd` command. 

```
sudo dd if=~/<path to os image>.iso of=<USB device> \
  bs=4M status=progress conv=fsync
```
> [!WARNING]
> `dd` will overwrite the destination device, destroying any existing data. Make sure you've identified the correct USB drive before proceeding.

You might look at this and think it looks a lot like the `cp` command. However, while `cp` copies files into a filesystem, `dd` copies raw data from one location to another.

With `cp`, you would be copying the ISO as a regular file onto the USB drive. The computer would see a USB filesystem containing an ISO file.

With `dd`, we're overwriting the USB drive with the ISO's raw data, including its boot structure. This allows the USB drive to be used as bootable installation media.


### In Conclusion 


I found out later reading the man page of pamac with `man pamac.conf` that all I had to do to add Third Party Packages was add the line `EnableAUR` to `/etc/pamac.conf` thus making this experience more of an opportunity to learn how to read. 

However my bootable usb did work and I was able to try a new Linux OS, [Manjaro](https://manjaro.org/).
I now run this on my personal machine and laptop. 

![pamac search results after enableAUR](balenca_found.png)

----
