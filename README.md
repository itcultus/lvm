# itcultus.lvm

An Ansible role for LVM configuration on Linux systems. The role is designed to 
handle the whole LVM stack, from disk discovery by serial number to creating 
volume groups, logical volumes, filesystems, and managing mount points.

## Features

- **Automatic Disk Discovery**: Find disks by serial number and automatically map them to device paths
- **Volume Group Management**: Create and configure LVM volume groups with custom options
- **Logical Volume Creation**: Define multiple logical volumes per volume group
- **Filesystem Management**: Create and configure filesystems (XFS, ext4, etc.)
- **Mount Point Automation**: Automatically create mount points and manage /etc/fstab entries
- **Flexible Configuration**: Mix static device paths with dynamic serial-based discovery

## Requirements

- Ansible 2.9 or higher
- Target systems running Linux with LVM support
- Required Ansible collections:
  - `community.general`
  - `ansible.posix`

## Installation

```bash
ansible-galaxy install itcultus.lvm
```

## Role Variables

### Main Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `itclvm_groups` | `[]` | List of volume group configurations (see examples below) |
| `itclvm_backup_fstab` | `false` | Whether to backup /etc/fstab before modifications |

### Volume Group Options

Each item in `itclvm_groups` supports the following attributes:

| Attribute | Required | Default | Description |
|-----------|----------|---------|-------------|
| `vgname` | Yes | - | Name of the volume group |
| `pvs` | Yes | - | List of physical volumes (device paths or discovery strings) |
| `lvs` | No | - | List of logical volume definitions |
| `pesize` | No | omit | Physical extent size (e.g., "4M", "8M") |
| `state` | No | `"present"` | Volume group state ("present" or "absent") |
| `vg_options` | No | omit | Additional options to pass to the `lvg` module |

### Logical Volume Options

Each item in the `lvs` list supports:

| Attribute | Required | Default | Description |
|-----------|----------|---------|-------------|
| `lv_name` | Yes | - | Name of the logical volume |
| `lv_size` | Yes | - | Size of the LV (e.g., "100G", "100%VG", "50%FREE") |
| `lv_filesystem` | No | xfs | Filesystem type to create (e.g., "xfs", "ext4") |
| `lv_mount` | No | true (if `lv_mpoint` is defined) | Whether to mount the filesystem |
| `lv_mpoint` | No | - | Mount point path (required if `lv_mount: true`) |
| `lv_mpoint_owner` | No | `"root"` | Owner of the mount point directory |
| `lv_mpoint_group` | No | `"root"` | Group of the mount point directory |
| `lv_mpoint_perm` | No | `"0755"` | Permissions of the mount point directory |
| `lv_mpoint_opts` | No | `"defaults"` | Mount options |
| `lv_mpoint_dump` | No | omit | Dump field in /etc/fstab |
| `passno` | No | omit | Pass number field in /etc/fstab |
| `fstab` | No | `true` | Whether to add to /etc/fstab |
| `create_fs` | No | `true` | Whether to create a filesystem |
| `lv_shrink` | No | omit | Allow shrinking the LV |
| `lv_snapshot` | No | omit | Name of the source LV for snapshots |
| `lv_thinpool` | No | omit | Name of the thin pool for thin volumes |
| `lv_active` | No | `true` | Whether the LV should be active |
| `lv_state` | No | `"present"` | LV state ("present" or "absent") |

### Disk Discovery Format

To use the automatic disk discovery by serial number, use the format:
```
discover,<serial_number>
```

The role will search for disks matching the serial number and automatically use 
the correct device path.

## Example Playbook

```yaml
---
- hosts: storage_servers
  become: true
  roles:
    - itcultus.lvm
  vars:
    itclvm_backup_fstab: true
    itclvm_groups:
      # Example 1: Volume group with discovered disk and static disk
      - vgname: testvg
        pvs:
          - discover,test_role_001  # Disk discovered by serial number
          - vdb                      # Static device name WITHOUT /dev/ prefix
        lvs:
          - lv_name: lv23
            lv_size: '100%VG'
            lv_filesystem: xfs
            lv_mount: true
            lv_mpoint: '/usr/local/extradisk'

      # Example 2: Simple volume group with one discovered disk
      - vgname: disk04
        pvs:
          - discover,test_role_005
        lvs:
          - lv_name: lv2
            lv_size: '100%VG'
            create_fs: false  # Just create LV, no filesystem

      # Example 3: Volume group with mount but no fstab entry
      - vgname: disk05
        pvs:
          - vde
        lvs:
          - lv_name: fnldisk
            lv_mount: true
            lv_mpoint: '/var/fnl'
            fstab: false  # Mount but don't add to /etc/fstab
```

## Usage Examples

### Basic Volume Group with Filesystem

Create a simple volume group with one disk and mount a filesystem:

```yaml
itclvm_groups:
  - vgname: data_vg
    pvs:
      - sdb
    lvs:
      - lv_name: data_lv
        lv_size: '50G'
        lv_filesystem: ext4
        lv_mount: true
        lv_mpoint: '/usr/local/data'
```

### Multiple Logical Volumes in One VG

Create multiple logical volumes in a single volume group:

```yaml
itclvm_groups:
  - vgname: multi_vg
    pvs:
      - sdc
      - sdd
    lvs:
      - lv_name: app_lv
        lv_size: '100G'
        lv_filesystem: xfs
        lv_mount: true
        lv_mpoint: '/usr/share/app'
      - lv_name: logs_lv
        lv_size: '50G'
        lv_filesystem: xfs
        lv_mount: true
        lv_mpoint: '/var/log/app'
      - lv_name: backup_lv
        lv_size: '200G'
        lv_filesystem: xfs
        lv_mount: true
        lv_mpoint: '/usr/local/backup'
```

### Using Disk Discovery by Serial Number

Automatically discover and use disks by their serial numbers:

```yaml
itclvm_groups:
  - vgname: cloud_vg
    pvs:
      - discover,WD-WCAV12345678
      - discover,ST2000DM001-ABC123
    lvs:
      - lv_name: storage
        lv_size: '100%VG'
        lv_filesystem: xfs
        lv_mount: true
        lv_mpoint: '/mnt/storage'
```

### LV Without Filesystem (Raw Block Device)

Create a logical volume without a filesystem for use as a raw block device:

```yaml
itclvm_groups:
  - vgname: raw_vg
    pvs:
      - sde
    lvs:
      - lv_name: raw_lv
        lv_size: '500G'
        create_fs: false
```

### Custom Mount Options and Permissions

Configure custom mount options and directory permissions:

```yaml
itclvm_groups:
  - vgname: webapp_vg
    pvs:
      - sdf
    lvs:
      - lv_name: webapp_lv
        lv_size: '100G'
        lv_filesystem: xfs
        lv_mount: true
        lv_mpoint: '/var/www/app'
        lv_mpoint_owner: 'www-data'
        lv_mpoint_group: 'www-data'
        lv_mpoint_perm: '0775'
        lv_mpoint_opts: 'noatime,nodiratime'
```

### Percentage-Based Sizing

Use percentage-based sizing for flexible space allocation:

```yaml
itclvm_groups:
  - vgname: flex_vg
    pvs:
      - sdg
    lvs:
      - lv_name: data_lv
        lv_size: '70%VG'  # Use 70% of volume group
        lv_filesystem: xfs
        lv_mount: true
        lv_mpoint: '/data'
      - lv_name: cache_lv
        lv_size: '30%FREE'  # Use 30% of remaining free space
        lv_filesystem: ext4
        lv_mount: true
        lv_mpoint: '/cache'
```

## Important Notes

- **Idempotency**: The role is fully idempotent and safe to run multiple times
- **Serial Number Discovery**: Disk serial numbers must be unique and match exactly
- **Device Naming**: When not using discovery, ensure device paths are correct for your system
- **Filesystem Creation**: Setting `create_fs: false` allows you to manage filesystems separately
- **fstab Management**: Set `fstab: false` if you want to mount without adding to /etc/fstab
- **Backup**: Enable `itclvm_backup_fstab: true` to backup /etc/fstab before modifications

### VMWare notes
I am not aware of a method to predefine disk serials/UUIDs. However, if you may 
assign a UUID on each disk when you create a VM. I was not able to find a safe
and repeatable method to retrieve these UUIDs and safely assign them to LVM as 
a general method. Feel free to propose an improvement if you know one. 

## Dependencies

* `community.general`

## License

GPLv3

## Support

For questions or issues, please open an issue on the project repository.

## Author Information

Peter Tselios  
ITCultus LTD
