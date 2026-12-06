# Enterprise Backup & Disaster Recovery Lab

An isolated client-server backup environment built with **VirtualBox**, **Ubuntu Server 26.04 LTS** and **UrBackup 2.5.38**. A central backup server protects a separate client server. I simulated accidental file deletion and recovered the file from the backup server.

## Objective

Build a small, enterprise-style backup setup and prove it works end to end:

1. Back up a client server to a central master server.
2. Run a full backup, then incremental backups.
3. Delete a file on the client (simulated failure).
4. Restore the file from the master and verify it.

## Architecture

```
            Windows 11 laptop (VirtualBox host only,
            not a backup client or server)
 ┌──────────────────────────────────────────────────────┐
 │                                                      │
 │   BACKUP-MASTER                CLIENT-SERVER         │
 │   Ubuntu Server 26.04          Ubuntu Server 26.04   │
 │   UrBackup Server 2.5.38       UrBackup Client 2.5.31│
 │   192.168.100.10               192.168.100.20        │
 │   Disk 1: 40 GB OS             Disk: 25 GB           │
 │   Disk 2: 60 GB -> /backups    ~/company_data (test) │
 │        │                            │                │
 │        └──── Internal network "backupnet" ───────────┘
 │                                                      │
 └──────────────────────────────────────────────────────┘
   Adapter 1 on each VM: NAT (internet for package installs)
   Adapter 2 on each VM: Internal Network "backupnet" (backup traffic)
```

| Component | BACKUP-MASTER | CLIENT-SERVER |
|---|---|---|
| OS | Ubuntu Server 26.04.1 LTS | Ubuntu Server 26.04.1 LTS |
| RAM / CPU | 4 GB / 2 vCPU | 2 GB / 1 vCPU |
| Disks | 40 GB OS + 60 GB backup disk | 25 GB |
| Backup network IP | 192.168.100.10/24 | 192.168.100.20/24 |
| Software | UrBackup Server | UrBackup Client |

The lab uses dummy data only.

## Setup

### 1. Virtual machines and network

Two VMs were created in VirtualBox. Each has a NAT adapter for package downloads and a second adapter on the internal network `backupnet`.

![VMs](screenshots/d1-vms-created.png)
![Adapter 2](screenshots/d1-network-adapter2.png)

Note: VirtualBox displays "Ubuntu 25.04" because that was the OS type selected when creating the VM. The installed version is Ubuntu Server 26.04.1 LTS.
Then click Commit changes.

### 2. Backup storage

A dedicated 60 GB virtual disk was formatted as ext4 and mounted at `/backups`. It was added to `/etc/fstab` by UUID so it survives reboots. Keeping backups on a separate disk from the OS is standard practice.

![Disks](screenshots/d1-disks.png)
![Backup disk](screenshots/d2-backup-disk.png)

### 3. Static IP addressing

Static IPs were set with netplan on the second adapter (`enp0s8`).

![Master IP](screenshots/d2-master-ip.png)

Connectivity was tested in both directions with 0% packet loss.

![Client to master](screenshots/d2-client-ping-master.png)
![Master to client](screenshots/d2-master-ping-client.png)

### 4. UrBackup server

UrBackup is not in Ubuntu's default repositories, so I added the official PPA (`ppa:uroni/urbackup`) and installed `urbackup-server`. The backup storage path was set to `/backups`. An admin user was created to protect the web interface.

![Server running](screenshots/d3-server-running.png)
![Storage path](screenshots/d3-storage-path.png)

### 5. UrBackup client

The client was added as an Internet/active client in the web interface. The installer was downloaded from the master over `backupnet`, and the server URL was set to `urbackup://192.168.100.10`. I chose "no snapshot mechanism", because this lab only does file backups. The client shows as online.

![Client online](screenshots/d3-client-online.png)

### 6. Backups

The folder `~/company_data` was added as a backup path. A full file backup was run first, then incremental backups after adding a new file.

![Test data](screenshots/d4-test-data.png)
![Backups completed](screenshots/d4-backups-completed.png)

The backups exist on the master's dedicated disk, in dated folders:

![Backups in repository](screenshots/d4-backup-in-repository.png)

## Disaster recovery test

1. `Employee_Data.txt` was deleted from the client with `rm`.
2. Web restore was enabled on the client with `RESTORE=server-confirms` in `/etc/default/urbackupclient`. Linux clients ship with it disabled.
3. The file was restored from the master through the UrBackup web interface.
4. The file was verified on the client: it returned with its original content and timestamp.

![After restore](screenshots/d5-after-restore.png)
![Restore activity](screenshots/d5-restore-activity.png)
![Backup list](screenshots/d5-backup-list.png)

## Results

| Test | Result |
|---|---|
| Master and client reach each other | Passed (0% packet loss) |
| Full file backup | Passed |
| Incremental file backups | Passed |
| Backups stored on the dedicated 60 GB disk | Passed |
| Delete a file on the client | Done |
| Restore the file from the master | Passed (restore logged in UrBackup) |

## Troubleshooting notes

| Problem | Cause | Fix |
|---|---|---|
| Could not log in to download VMware Workstation Pro | Broadcom portal login issues | Switched to Oracle VirtualBox |
| Installer showed `watchdog: soft lockup` messages | VM short on CPU time during heavy disk activity | Waited; harmless, reduced background apps |
| VM booted back into the installer after install | ISO still attached | Removed the disk from the virtual drive |
| `Unable to locate package urbackup-server` | Not in the default Ubuntu repositories | Added the official UrBackup PPA |
| Client showed "No paths to backup configured" | Status was stale and the client was an Internet/active client | Set the directory on the server side, restarted the client, and started the backup |
| No Restore button | Restores are disabled by default on Linux clients | Set `RESTORE=server-confirms` and restarted the client service |

## Limitations

- This is a lab: no off-site copy, encryption at rest or backup of the backup server itself.
- No snapshot mechanism was used, so image backups are not supported and files being written during a backup are not captured consistently.
- Small test data set (a few bytes), so performance and deduplication were not tested.
- Only the Ubuntu client was tested.

## What I learned

- Building a client-server backup design with a separate storage disk.
- Isolating backup traffic on its own network.
- Full vs incremental backups and how recovery points work.
- Configuring and verifying a restore, not just a backup.
- Diagnosing problems from logs, status pages and service output.

## Tools

VirtualBox, Ubuntu Server 26.04.1 LTS, UrBackup Server 2.5.38, UrBackup Client 2.5.31, netplan, ext4, fstab.
