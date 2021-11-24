# AutoHCK Installer

This repository contains scripts to deploy HCK-CI solution on a local server.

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
  1. define at least "REPOS_DIR", "ISO_PATH", "IMAGES_PATH", "WORKSPACE_PATH" environment variables
  1. run `bash install.sh --silent` as a root.

### Installation for VirtIO-Win upstream CI (Jenkins agent)

  1. reserve new machine at beaker (at least 12 CPU cores, 24G RAM)
  1. ssh to reserved machine
  1. export AUTOHCK_DIR='/root/Prometheus/auto_hck'
  1. install HCK-CI solution
  1. copy `.env`, `lib/config/*.crt`,  `lib/resultuploaders/dropbox.json` from `virtlab1009.lab.eng.rdu2.redhat.com`
  1. copy OS images to IMAGES_PATH from `virtlab1009.lab.eng.rdu2.redhat.com`
  1. *create jenkins node*

## Supported environment variables

  + REPOS_DIR - path to repositories directory
  + ISO_PATH - path to ISO directory
  + IMAGES_PATH - path to images directory
  + WORKSPACE_PATH - path to workspace directory
  + NET_BRIDGE - AutoHCK bridge name
  + NET_BRIDGE_SUBNET - AutoHCK bridge subnet (first three octet)
  + QEMU_DIR - QEMU repository custom path
  + DHCP_DIR - DHCP server configuration repository custom path
  + TOOLSHCK_DIR - Tools HCK repository custom path
  + HLK_SETUP_SCRIPTS_DIR - HLK Setup scripts repository custom path
  + EXTRA_SOFTWARE_DIR - extra software repository custom path
  + HLK_PLAYLISTS_DIR - HLK playlists repository custom path
  + HCK_FILTERS_DIR - HCK filters custom path
  + AUTOHCK_DIR - AutoHCK repository custom path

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
