# AutoHCK Installer

This repository contains scripts to deploy the HCK-CI solution on a local server.

## Supported OS

The installation process has been tested at the following OSes:

1. Ubuntu 20.04
2. Fedora 32, 35

## Pre-requirements

Install the latest version of the following tools:

1. docker - to run DHCP server tests

## Docker pre-configuration (optional)

Docker will be used to prepare images for DHCP server testing.
It will pull all images automatically. But if you need to [increase rate limits](https://www.docker.com/increase-rate-limits)
at your system, then do this before installation. Use the `docker login` command for this.

## Installation

To install the HCK-CI solution run `bash install.sh` as a root.

### Silent installation

To install HCK-CI solution in silent mode:
  1. define at least "REPOS_DIR", "ISO_PATH", "IMAGES_PATH", "WORKSPACE_PATH" environment variables ([details](#supported-environment-variables))
  1. run `bash install.sh --silent` as a root.

### Installation for VirtIO-Win upstream CI (Jenkins agent)

  1. ssh to a new machine (at least 12 CPU cores, 24G RAM)
  1. export AUTOHCK_DIR='/root/Prometheus/auto_hck'
  1. install HCK-CI solution
  1. copy `.env`, `lib/config/*.crt`, `lib/resultuploaders/dropbox.json` from an existing agent
  1. copy OS images to IMAGES_PATH from an existing agent
  1. *create jenkins node*

## Supported environment variables

  + REPOS_DIR - path to repositories directory, contains all dependencies.
  + ISO_PATH - path to ISO directory, contains all ISO for image installation.
  + IMAGES_PATH - path to images directory. This directory needs to have enough free storage to hold the images (~ 50Gb for one platform)
  + WORKSPACE_PATH - path to workspace directory. See [workspace](https://github.com/HCK-CI/AutoHCK/wiki#workspace) for details. This directory needs to have enough free storage.
  + NET_BRIDGE - AutoHCK bridge name (will be created if not exist, default: 'br_autohck').
  + NET_BRIDGE_SUBNET - AutoHCK bridge subnet (first three octet) (default: '192.168.0.').
  + QEMU_DIR - custom path for QEMU repository (default: REPOS_DIR/qemu).
  + DHCP_DIR - custom path for DHCP server configuration repository (default: REPOS_DIR/DHCPServerSetup).
  + TOOLSHCK_DIR - custom path for Tools HCK repository (default: REPOS_DIR/toolsHCK).
  + HLK_SETUP_SCRIPTS_DIR - custom path for HLK Setup scripts repository (default: REPOS_DIR/HLK-Setup-Scripts).
  + EXTRA_SOFTWARE_DIR - custom path for extra software repository (default: REPOS_DIR/extra-software). Notes, some of the extra software is very big ~5Gb, check directory free space, or move this repository to another location.
  + HLK_PLAYLISTS_DIR - custom path for HLK playlists repository (default: REPOS_DIR/hlkplaylists).
  + HCK_FILTERS_DIR - custom path for HCK filters (default: REPOS_DIR/hckfilters).
  + AUTOHCK_DIR - custom path for AutoHCK repository (default: REPOS_DIR/AutoHCK).

## Examples

```
export REPOS_DIR='/root/HCK-CI/repos'
export AUTOHCK_DIR='/root/AutoHCK'
export HLK_SETUP_SCRIPTS_DIR='/data/HCK-CI/HLK-Setup-Scripts'
bash install.sh
```

```
export REPOS_DIR='/root/HCK-CI/repos'
export ISO_PATH='/root/HCK-CI/iso'
export IMAGES_PATH='/root/HCK-CI/images'
export WORKSPACE_PATH='/root/HCK-CI/workspace'
export NET_BRIDGE='br_custom'
export AUTOHCK_DIR='/root/AutoHCK'
bash install.sh --silent
```
