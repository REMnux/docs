---
description: Steps to write a Salt state file for a new REMnux tool, from cloning REMnux/salt-states and testing in Docker to opening a pull request.
---

# Contribute a Salt State File

If there's a malware analysis tool you'd like to see as part of the REMnux distro, consider creating the Salt State file that would allow the tool to be included. The following steps explain how you can build such a file.

{% hint style="info" %}
Before starting this work, consider [reaching out to Lenny Zeltser](https://zeltser.com/about) to confirm that it makes sense to include the tool as part of REMnux. Also, become familiar with the way REMnux uses [Salt Stack](../../behind-the-scenes/technologies/saltstack-management.md) to manage the installation and configuration of tools.
{% endhint %}

## 1. Install Git and Docker

Follow the steps appropriate for your Operating System to install [Git](https://git-scm.com) and [Docker](https://www.docker.com/products/docker-desktop) on your system.

## 2. Clone the REMnux/salt-states Repository

Get a copy of the current REMnux/salt-states repository, which contains the REMnux Salt State files. A common way to do this is to run:

```
git clone https://github.com/REMnux/salt-states.git
```

## 3. Create the Salt State File

Determine in which subdirectory under salt-states/remnux your new Salt State file should reside. Common locations are:

* For Ubuntu packages: `packages`
* For Python packages: `python3-packages`
* For Node.js packages: `node-packages`
* For Perl packages: `perl-packages`
* For Ruby gems: `rubygems`
* For tools distributed as compiled or JAR files: `tools`
* For scripts that aren't installable using a package manager: `scripts`

Instead of attempting to create a file from scratch, consider identifying a State File that operates similarly to what you have in mind, and copying its contents to form the basis of your new file.

{% hint style="success" %}
The State File should fully describe all dependencies of the software you're aiming to install. When crafting the file, assume that the installation will occur on a pristine, minimal system without any existing packages. Be sure to explicitly specify all the dependencies.
{% endhint %}

## 4. Test the Salt State File

Once the State File is ready, test it locally by running it in a Docker container. The easiest way to do it is to run the [dev-state.sh](https://github.com/REMnux/salt-states/blob/master/.ci/dev-state.sh) script, which is a part of the REMnux/salt-states repository in the .ci directory.

{% hint style="info" %}
The dev-state.sh script is a wrapper around Docker. It retrieves and launches the baseline container "[remnux/saltstack-tester](https://hub.docker.com/r/remnux/saltstack-tester)" built for testing State Files. The container is just the base Ubuntu OS without any optional packages, plus Salt Stack. This minimal state allows you to confirm that the State File you'll be testing specifies all the dependencies for the new tool.
{% endhint %}

Once you're at the command prompt inside the tester container, direct SaltStack to process your new Salt State file by running this command in the container:

```
salt-call -l debug --local --retcode-passthrough --state-output=mixed state.sls STATE-PATH
```

In the command above, replace "STATE-PATH" with the Salt Stack path to your new file using dots instead of slashes. For example, if you were running peframe.sls, which is in remnux/python3-packages, you'd specify `remnux.python3-packages.peframe`.

The command will produce verbose debug-level output, so you can diagnose any issues. Adjust your new Salt State file to address whichever problems arise, so the `salt-call` command completes successfully.

## 5. Add Metadata to the Salt State File

To make sure the tool is properly included in the REMnux tool listing, include the following metadata comments on top of your Salt State file to describe the tool:

```
# Name: 
# Website: 
# Description: 
# Category: 
# Author: 
# License: 
# Notes: 
```

Use two optional fields to tell users which processor architectures the tool works on. REMnux installs on amd64 systems, which have Intel or AMD processors, and on ARM-based arm64 systems. When REMnux installs the tool on both, omit the `Architecture` field. When it can install the tool on only one, add an `Architecture` line after the `License` line. Then add a note for users of the other architecture:

```
# Architecture: amd64
# Arm64: Use file or Detect It Easy instead.
```

Finish a single-architecture tool by naming an alternative and skipping the installation on the other architecture. In the note, name an alternative tool, or write "No alternative identified." Then wrap the installation steps in an `osarch` check, as [trid.sls](https://github.com/REMnux/salt-states/blob/master/remnux/tools/trid.sls) does. On the unsupported architecture, add a `test.show_notification` state instead. Its text should start with `Skipped on arm64:`, or `Skipped on amd64:` for an arm64-only tool.

When some of a tool's features don't work on arm64, describe the gap in an `Arm64` note. Leave out the `Architecture` line, because REMnux still installs the tool on both architectures. Here's the note for peepdf-3: `# Arm64: JavaScript emulation is unavailable.` That way, arm64 users know what to expect before they reach for the feature.

Two REMnux scripts display and check these fields. The `update-docs.py` script uses them to show each tool's architectures, alternatives, and limitations on this site. When you submit your pull request, a GitHub workflow will run `audit-arch.py`, which renders your State File for each architecture. The script will then compare the renders with your `Architecture` field. If the script reports differences between the two architectures, add them with a one-line reason to the `.ci/arch-acks.json` file.

## 6. Update the Directory's init.sls File

Add a reference to your new State File in the `init.sls` file in the same directory. This file controls which states are included in the REMnux installation. Without this entry, your new tool won't be installed as part of the distro.

## 7. Create a Pull Request

Once you have a working, tested Salt State file in the local copy of the REMnux/salt-states repository, [create a GitHub pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) for that repo, so your file may be considered for inclusion in the REMnux distro. If the pull request isn't working, consider submitting the file to Lenny Zeltser [by email](https://zeltser.com/about).
