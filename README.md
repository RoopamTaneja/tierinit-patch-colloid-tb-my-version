# README

Picked directly from colloid-tb repository, none of this is my own work.

To make node 1 have a lower memory tier than node 0 when they are both having same memory type (and in same tier as a result). You can edit tierinit.c to modify that.

Added source files I had to edit to support tierinit module, namely memory-tiers.c and memory-tiers.h, added `//patch-colloid` at places of change so that guide you.

Please note I did these modifications for linux-6.17.1, yours may differ as per your kernel version.

Once you have made these changes and built the kernel:

To activate : 
```bash
make
sudo insmod tierinit.ko
```

Make sure to check `ls /sys/devices/virtual/memory_tiering`.

```bash
sudo rmmod tierinit
```

My patch changes were mainly about having FARMEM node as 1 and `put_memory_type` instead of `destroy_memory_type` (that's basically a 6.17.1 vs 6.3 thing). Rest it's bascially the change suggested in colloid-tb's code, so please refer that in case of any issue : [colloid-tb tierinit](https://github.com/Kadle11/colloid-tb/tree/master/tpp/tierinit). 

Cheers!!

