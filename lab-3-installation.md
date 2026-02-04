# Lab 3: Installing and Running Your Custom Image

## Overview

Now that you've built your custom Bluefin image, it's time to install it and see your customizations in action. In this lab, you'll create a VM, install your custom OS, and verify that everything works as expected.

## Time Required

30-40 minutes

## Learning Objectives

- Install your custom image in a virtual machine
- Complete the initial setup process
- Verify your customizations (Wireshark, custom files)
- Understand the atomic update model
- Learn how to update to new image versions

## Prerequisites

- Completed Lab 2 (custom image built)
- Virtualization software installed (VirtualBox, VMware, libvirt/qemu, etc.)
- At least 50GB free disk space
- At least 4GB RAM available for the VM
- Already downloaded https://download.projectbluefin.io/bluefin-stable-x86_64.iso

## Step 1: Prepare Your ISO

### 1.1 Download the ISO

If you haven't already downloaded the BlueFin ISO, you should download it now from: https://download.projectbluefin.io/bluefin-stable-x86_64.iso

## Step 2: Create the Virtual Machine

We'll assume you're familiar with your virtualization platform. Here are the recommended settings:

### 2.1 VM Configuration

**Basic Settings:**
- **Name**: `workstation-as-code-lab`
- **Type**: Linux
- **Version**: Fedora (64-bit)

**Resources:**
- **RAM**: 4GB minimum (8GB recommended)
- **CPU**: 2 cores minimum (4 recommended)
- **Disk**: 32GB (dynamic allocation is fine)

**Additional Settings:**
- **Graphics**: Enable 3D acceleration if available
- **Network**: NAT or Bridged (ensure internet access)
- **Shared Clipboard**: Enabled (for convenience)

### 2.2 Mount the ISO

- Set your downloaded ISO as the boot device
- Ensure the VM is set to boot from optical drive first

### 2.3 Start the VM

Power on the VM. You should see the Fedora/Bluefin boot menu.

## Step 3: Install Bluefin

### 3.1 Boot from ISO

1. Select "Install Bluefin" or "Start Fedora" from the boot menu
2. Wait for the live environment to load
3. You should see a desktop environment

### 3.2 Launch the Installer

The installer should auto start, but if not, look for the "Install to Hard Drive" icon on the desktop, or:

1. Open Activities/Applications
2. Search for "Install"
3. Launch the installer

### 3.3 Installation Wizard

Follow the installation wizard:

**Language & Keyboard Layout:**
- Select your language and keyboard layout
- Click "Next"

**Time & Date:**
- Set your timezone
- Click "Next"

**Installation Destination:**
- Select your VM's virtual disk (it should be automatically selected)
- Click "Next"

Note that Bluefin can only install to an entire disk at this time - multi-boot scenarios are not supported.

**Storage configuration**
- Select whether to encrypt your data
- Click "Next"

### 3.4 Begin Installation

1. Review your settings
2. Click "Erase data and install"
3. Wait for the installation to complete (~10-20 minutes)

### 3.5 Complete Installation

1. When installation completes, click "Exit to Live Desktop"
2. Shutdown or reboot the VM
3. **Unmount/remove the ISO** from the VM settings
4. Start the VM again

## Step 4: First Boot

### 4.1 Boot Your Installation

1. Start the VM
2. If presented with a boot menu, select your Bluefin installation
3. Wait for the system to boot

### 4.2 First Boot Setup

When the Welcome wizard opens:
- Select your preferred language and press "Next"
- Set your preferred keyboard layout and press "Next"
- Turn location services on or off as required and press "Next"
- Set the timezone for your system and press "Next"
- Enter your name and username and press "Next"
- Set a password for your user account and press "Next"

That's it! Now press "Start using Bluefin" and the desktop environment will load. You can take or skip the tour as you prefer.

## Step 5: Rebase onto your custom image

Now it's time for us to rebase our installaton onto the custom image you just built. This is a two step process which does involve two reboots, but this is a one off and won't be required for future upgrades (unless you rebase the image again in future to a different one).

### Step 5.1 - Rebase to an unsigned image

```bash
sudo rpm-ostree rebase ostree-unverified-registry:ghcr.io/YOUR_USERNAME/my-custom-bluefin:latest
sudo systemctl reboot
```

### Step 5.2 - Rebase to the signed image

```bash
sudo rpm-ostree rebase ostree-image-signed:docker://ghcr.io/YOUR_USERNAME/my-custom-bluefin:latest
sudo systemctl reboot
```

## Step 6: Verify Your Customizations

Now let's verify that your customizations from Lab 2 are present.

### 6.1 Check MOTD (Message of the Day)

Open a terminal (Activities → Terminal or Ctrl+Alt+T) and run:

```bash
cat /etc/motd
```

You should see your custom MOTD banner:

```
╔══════════════════════════════════════════════════════════╗
║                                                          ║
║         WORKSTATION AS CODE - CFGMGMTCAMP 2026           ║
...
```

If you see this, your files were successfully included!

### 6.2 Verify Wireshark Installation

Check if Wireshark was installed:

```bash
rpm -q wireshark
```

Should output something like:
```
wireshark-4.x.x-x.fc42.x86_64
```

Or use:

```bash
which wireshark
```

Should output:
```
/usr/bin/wireshark
```

You can also launch it from the Applications menu:
1. Activities → Show Applications
2. Search for "Wireshark"
3. It should be there!

**Note**: You may need to configure permissions to capture packets.

### 6.3 Check System Information

Verify you're running Bluefin:

```bash
cat /etc/os-release
```

Look for:
```
NAME="Fedora Linux"
# or
PRETTY_NAME="Fedora Linux 42..."
```

Check the image version:

```bash
sudo rpm-ostree status
```

This shows your current image and deployment information.

## Step 7: Understanding Atomic Updates

Bluefin uses an atomic update model. Let's understand how it works.

### 7.1 Check Current Status

```bash
sudo rpm-ostree status
```

Output shows:
- Current deployment (what you're running now)
- Available updates (if any)

### 7.2 How Updates Work

**Traditional Package Manager:**
```
dnf install package → modifies running system → hope nothing breaks
```

**Atomic Updates:**
```
New image built → downloaded in background → applied on reboot → can rollback if issues
```

**Key Concepts:**

- **Deployment**: A bootable system image
- **Atomic**: All or nothing - either the full update applies or none of it does
- **Rollback**: Can always boot to previous deployment
- **Declarative**: System converges to desired state defined in recipe.yml

### 7.3 Staged Updates

When a new image is available:

```bash
sudo rpm-ostree upgrade
```

This stages the new image for deployment on next boot.

```bash
sudo systemctl reboot
```

On boot, the GRUB menu shows:
- New deployment (default)
- Previous deployment (rollback option)

### 7.4 Manual Rollback

If something breaks:

```bash
sudo rpm-ostree rollback
sudo systemctl reboot
```

Or select the previous deployment from GRUB menu.

## Step 8: Understanding Image Updates

Your system can update from your custom image in GitHub.

### 8.1 How It Works

1. You push changes to your Git repository
2. GitHub Actions builds a new image
3. New image published to GitHub Container Registry
4. Your system checks for updates (automatic)
5. New image downloaded and staged
6. Applied on next reboot

### 8.2 Rebase to Your Custom Image (a recap)

As you've already seen, we start by installing from the generic Bluefin ISO, and then we need to rebase to our custom image. You can also follow this process if you ever decide to create a new custom image which has a different signing key (note if you create an image under the same repo - YES, you can have multiple images under one repo - with the same cosign key, then you can skip ahead to 8.4):

```bash
rpm-ostree rebase ostree-unverified-registry:ghcr.io/YOUR_USERNAME/bluefin-custom:latest
```

Replace `YOUR_USERNAME` with your GitHub username.

Then reboot:

```bash
systemctl reboot
```

**Note**: If you built and installed from your custom ISO, you're already on your custom image!

### 8.3 Verify Image Source

Check what image you're tracking:

```bash
rpm-ostree status
```

Look for the "origin" line - it should point to your GitHub Container Registry:

```
origin: ostree-unverified-registry:ghcr.io/YOUR_USERNAME/bluefin-custom:latest
```

### 8.4 Rebase onto the signed image

Once the unverfied image is installed and booted from, you can now rebase again to the signed, verified image just as we did earlier.

```bash
sudo rpm-ostree rebase ostree-image-signed:docker:ghcr.io/YOUR_USERNAME/my-custom-bluefin:latest
sudo systemctl reboot
```

## Step 9: Test the Update Workflow

Let's make a small change and see the update process in action.

### 9.1 Make a Small Change

On your host machine (not the VM), edit your repository:

```bash
cd bluefin-custom
```

Edit `files/system/etc/motd` and add a line:

```bash
echo "Updated on $(date)" >> files/system/etc/motd
```

### 9.2 Commit and Push

```bash
git add files/system/etc/motd
git commit -m "Update MOTD with timestamp"
git push
```

### 9.3 Wait for Build

Go to GitHub Actions and wait for the build to complete (~10-20 minutes).

### 9.4 Update Your VM

In your VM, check for updates:

```bash
rpm-ostree upgrade --check
```

If an update is available:

```bash
rpm-ostree upgrade
```

This downloads and stages the new image.

### 9.5 Apply Update

Reboot to apply:

```bash
systemctl reboot
```

### 9.6 Verify Update

After reboot, check the MOTD:

```bash
cat /etc/motd
```

You should see your timestamp update!

Check deployment history:

```bash
rpm-ostree status
```

You'll see two deployments - the new one (active) and the previous one (rollback available).

## Step 10: Explore the System

Take some time to explore your new system.

### 10.1 System Tools

**Terminal**:
```bash
# ZSH is the default shell
echo $SHELL

# Many modern tools pre-installed
htop  # System monitor
```

**Development Tools**:
- VSCode (if using bluefin-dx)
- Git
- Development containers support

**Applications**:
- Browse the pre-installed applications
- Note: Many apps are Flatpaks (containerized)

### 10.2 Understanding the Filesystem

**Immutable Parts**:
```bash
# Try to modify system files (won't work)
sudo touch /usr/test-file
# Error: Read-only file system
```

**Mutable Parts**:
```bash
# Your home directory is normal
touch ~/test-file  # Works fine

# /etc is mutable (for configuration)
sudo touch /etc/test-file  # Works
```

### 10.3 Package Management

**System packages** (managed by image):
- Defined in recipe.yml
- Installed as part of OS image
- Updated atomically with system

**Flatpaks** (containerized apps):
```bash
flatpak list
flatpak install --user flathub org.gimp.GIMP
```

**Containers** (Podman/Docker):
```bash
podman run hello-world
```

## Troubleshooting

### Boot Issues

**VM won't boot**:
- Ensure ISO is unmounted after installation
- Check boot order in VM settings
- Verify sufficient RAM/disk space

**Stuck at boot screen**:
- Wait a few minutes (first boot can be slow)
- Check VM console for error messages

### Installation Issues

**Installer won't start**:
- Verify ISO is not corrupted (re-download if needed)
- Check VM has enough RAM (4GB minimum)
- Try mounting ISO again

**Installation fails**:
- Ensure VM disk is at least 32GB
- Check VM has network connectivity
- Review installer error messages

### Customization Issues

**MOTD not showing**:
- Check if file was included in image: `cat /etc/motd`
- Verify recipe.yml had correct file path
- Rebuild image if needed

**Wireshark not installed**:
- Check: `rpm -q wireshark`
- Verify recipe.yml included it in `install:` section
- Check GitHub Actions build logs for errors

### Update Issues

**Can't find updates**:
- Check internet connectivity
- Verify image URL: `rpm-ostree status`
- Ensure GitHub Container Registry package is public
- Wait - updates may not be immediate

**Rebase failed**:
- Check image name and URL
- Verify image was published successfully
- Use `ostree-unverified-registry:` prefix

## Key Takeaways

- Your custom OS image installs like any other OS
- All customizations are included in the base image
- Atomic updates provide safe, rollback-able system updates
- Changes to your repository automatically create new images
- Your system can update from your GitHub Container Registry
- The system is immutable by design - changes go through Git

## Verification Checklist

Before moving to the next lab:

- [ ] VM created and running
- [ ] Custom Bluefin image installed
- [ ] Can login and access desktop
- [ ] MOTD displays custom message
- [ ] Wireshark is installed and accessible
- [ ] Understand rpm-ostree status output
- [ ] Successfully tested an update workflow (optional)

## Next Steps

Great work! You now have a running system built entirely from code. In the next lab, we'll set up Gopass to manage secrets securely, starting with creating an SSH keypair.

---

**Previous**: [Lab 2: Building Your Custom OS with BlueBuild](lab-2-bluebuild.md)
**Next**: [Lab 4: Managing Secrets with Gopass](lab-4-gopass.md)
