# LVM — Logical Volume Manager

A plain partition is rigid: fixed size at creation. Grow your data? You have to shrink another partition and risk data loss. **LVM** adds a flexible layer so you can grow / shrink / move / snapshot storage on the fly.

## The LVM three-layer model

```
Physical Volume (PV)     ←  a disk or partition (/dev/sdb1)
        ↓ added to
Volume Group (VG)        ←  a "pool" of PVs (one or many)
        ↓ carved into
Logical Volume (LV)      ←  what you actually mount (formatted with ext4/xfs/...)
```

Practical analogy: think of PVs as bricks, VG as a wall built from them, LVs as rooms you partition off inside the wall — and you can grow rooms by knocking out walls and adding more bricks.

## When to use LVM

✅ You want flexibility — grow volumes online as data grows.
✅ You need snapshots for backups.
✅ You want to span multiple disks transparently.

❌ Single-disk laptop where you don't change layouts.
❌ Embedded / appliance with fixed simple storage.

Most enterprise / cloud Linux uses LVM by default for `/` and `/var`.

## Creating an LVM stack from scratch

### 1. Prepare disks → PVs

Suppose you have two empty disks: `/dev/sdb` and `/dev/sdc`.

```bash
$ sudo pvcreate /dev/sdb /dev/sdc
$ sudo pvs                # list PVs
$ sudo pvdisplay          # verbose
```

You can use a whole disk or just a partition (`/dev/sdb1`). Whole-disk is simpler.

### 2. Group them into a VG

```bash
$ sudo vgcreate mydata /dev/sdb /dev/sdc        # create VG "mydata"
$ sudo vgs                 # list VGs
$ sudo vgdisplay mydata
```

The new VG `mydata` has the combined free space of both disks.

### 3. Carve out LVs

```bash
$ sudo lvcreate -L 50G -n data mydata           # 50GB LV named "data" in VG "mydata"
$ sudo lvcreate -l 100%FREE -n logs mydata      # use all remaining space
$ sudo lvs
$ sudo lvdisplay
```

The LV's device path is `/dev/<vg>/<lv>` → `/dev/mydata/data`.

### 4. Format and mount

```bash
$ sudo mkfs.ext4 /dev/mydata/data
$ sudo mkdir /data && sudo mount /dev/mydata/data /data
$ df -h /data
```

Add to `/etc/fstab` using the LV's path:

```
/dev/mydata/data  /data  ext4  defaults  0 2
```

## Growing an LV (the killer feature)

Say `/data` is full. Two scenarios:

### Scenario A: VG has free space

```bash
$ sudo vgs                                          # check VFree
$ sudo lvextend -L +10G /dev/mydata/data           # add 10GB
$ sudo resize2fs /dev/mydata/data                   # grow ext4 to match
# For xfs: sudo xfs_growfs /data
```

Or combine both steps with `-r`:

```bash
$ sudo lvextend -L +10G -r /dev/mydata/data
```

All done online. No unmount needed.

### Scenario B: VG is full — add another disk

```bash
$ sudo pvcreate /dev/sdd                           # new disk
$ sudo vgextend mydata /dev/sdd                    # add to VG
$ sudo lvextend -L +500G -r /dev/mydata/data       # grow LV
```

This is why LVM is so powerful for servers.

## Shrinking an LV (be careful)

EXT4 supports shrinking; XFS does NOT.

```bash
$ sudo umount /data
$ sudo e2fsck -f /dev/mydata/data
$ sudo resize2fs /dev/mydata/data 30G              # shrink filesystem first
$ sudo lvreduce -L 30G /dev/mydata/data            # then shrink LV
$ sudo mount /data
```

> **Order matters:** shrink filesystem, THEN shrink LV. Reverse order corrupts data.

## Snapshots — instant backup point

LVM snapshots use **copy-on-write**: they record only the *changes* since the snapshot was taken. Cheap and fast.

```bash
$ sudo lvcreate -L 5G -s -n data_snap /dev/mydata/data
# Use the snapshot as a read-only mount or to make consistent backups:

$ sudo mount -o ro /dev/mydata/data_snap /mnt/snap
$ rsync -a /mnt/snap/ /backup/today/
$ sudo umount /mnt/snap
$ sudo lvremove /dev/mydata/data_snap
```

The 5G is the space available for changes — once it fills, the snapshot becomes invalid. Size it based on how much data churn you expect during the backup window.

## Inspecting and troubleshooting

```bash
$ sudo pvs    # short  PV summary
$ sudo vgs    # short  VG summary
$ sudo lvs    # short  LV summary

$ sudo pvdisplay
$ sudo vgdisplay
$ sudo lvdisplay

$ sudo lsblk          # tree view including LVs
$ sudo dmsetup info   # device-mapper details
```

## Removing things

```bash
$ sudo umount /data
$ sudo lvremove /dev/mydata/data            # remove LV
$ sudo vgremove mydata                       # remove VG (empty first)
$ sudo pvremove /dev/sdb                     # remove PV
```

Confirm carefully — these are destructive.

## Encryption + LVM

A common pattern: LUKS-encrypt a disk, put LVM on top so you can have flexible encrypted volumes.

```
Disk → LUKS-encrypted container → PV → VG → LVs (ext4/xfs)
```

Setup with `cryptsetup luksFormat`, then proceed with normal LVM commands on the unlocked device (`/dev/mapper/<name>`).

## TL;DR

- LVM layers: **PV** (disk/partition) → **VG** (pool) → **LV** (mounted as a filesystem).
- Grow on the fly: `lvextend -L +XG -r /dev/vg/lv`.
- Snapshots = cheap, copy-on-write backup points.
- Always shrink filesystem BEFORE shrinking the LV.
- Use LVM in any serious server setup. Worth the small initial complexity.

---

## Practice tasks (test VM only — destructive!)

1. Create two virtual disks. Make a VG from them, then a 1GB LV. Format ext4, mount it.
2. Add a third disk and extend the VG, then grow the LV by 500MB online.
3. Create a snapshot. Modify some files in the LV. Mount the snapshot and verify the old content is there.
4. Remove the snapshot and shrink the LV by 200MB (filesystem first!).
5. Tear everything down: lvremove, vgremove, pvremove.
6. Why is XFS not shrinkable, and does that matter for production?

➡️ Section complete! Next: [11 — Services & systemd](../11-services-systemd/)
