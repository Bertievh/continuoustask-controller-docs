---
title: Kubernetes ContinuousTask Controller release notes
description: Version history and change details for Kubernetes ContinuousTask Controller, including new features and improvements.
tags:
  - type/reference
  - role/automation-engineer
  - role/system-administrator
sidebar_label: 'Release notes'
---

# Kubernetes ContinuousTask Controller release notes

## 26

### 2.1.0

Requires matching ACS Continuous task 26.0.3.

Requires CA-Issued (or self generated) certificate for the connection between OpCon and the Kuberenetes ContinuousTask Controller Rest-API.

Currently supports NONE or OPCON as host system targets for automated OpCon task creation.
When OpCon tasks are created an default frequency of all days is used.

### What's new

:eight_spoked_asterisk: Included certificate requirement for a /api/heartbeat request .


