_**### For LVM thick volume:**_

```
=====================
  FIO bench Summary
  ioengine=sync
=====================
Random Write (4 jobs): IOPS: 2738 / BW: 10.7MiB/s
Random Write (8 jobs): IOPS: 3128 / BW: 12.2MiB/s
Random Write (16 jobs): IOPS: 2909 / BW: 11.4MiB/s

=====================
= FIO bench Summary =
= ioengine=libaio =
=====================
Random Write (4 jobs): IOPS: 3191 / BW: 12.5MiB/s
Random Write (8 jobs): IOPS: 3044 / BW: 11.9MiB/s
Random Write (16 jobs): IOPS: 3466 / BW: 13.6MiB/s
```
######################################################################################

_**### # For LVM thin volume:**_

```
=====================
  FIO bench Summary 
  ioengine=sync 
=====================
Random Write (4 jobs): IOPS: 2549 / BW: 9.96MiB/s
Random Write (8 jobs): IOPS: 2622 / BW: 10.2MiB/s
Random Write (16 jobs): IOPS: 2507 / BW: 9.79MiB/s

=====================
= FIO bench Summary =
= ioengine=libaio =
=====================
Random Write (4 jobs): IOPS: 2718 / BW: 10.6MiB/s
Random Write (8 jobs): IOPS: 2945 / BW: 11.5MiB/s
Random Write (16 jobs): IOPS: 3746 / BW: 14.6MiB/s
```