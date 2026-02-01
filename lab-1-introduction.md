# Lab 1: Introduction and Concepts

## Overview

Welcome to "Your Workstation as Code"! In this workshop, you'll learn to define your entire computing environment as version-controlled code. By the end, you'll have a reproducible, automated workstation setup that you can deploy to any machine.

## Time Required

15 minutes

## Learning Objectives

- Understand the concept of "Workstation as Code"
- Learn how Bluefin, Chezmoi, and Gopass work together
- Understand the benefits of this approach
- Preview what we'll build today

## The Problem

Traditional workstation setup is painful:

- **Manual Configuration**: Installing packages, tweaking settings, copying dotfiles
- **Undocumented Changes**: "What did I change six months ago to make this work?"
- **Not Reproducible**: New machine = days of setup and troubleshooting
- **Pets, Not Cattle**: Your laptop is a unique snowflake you're terrified to break
- **No Version Control**: Configuration drift over time with no way to roll back

## The Solution: Workstation as Code

What if your entire workstation configuration was:

- **Declarative**: "This is what my system should look like"
- **Version Controlled**: Every change tracked in Git
- **Reproducible**: Clone repos, reboot, done
- **Testable**: Build and test changes before deploying
- **Recoverable**: Disaster recovery in under an hour

This is infrastructure as code principles applied to personal computing.

## The Three Layers

Our solution uses three complementary technologies, each handling a different layer:

### 1. Bluefin + BlueBuild: The OS Layer

**What it does**: Defines your base operating system as code

- Base OS (Fedora Atomic Desktop with custom packages)
- System packages (RPMs, Flatpaks)
- System configuration files
- Services and daemons

**How it works**:
- You write a `recipe.yml` file defining your OS
- GitHub Actions builds a custom OS image
- Your system downloads and applies updates atomically
- Immutable OS - changes are declarative, not imperative

**Think of it as**: Docker for your desktop OS

### 2. Gopass: The Secrets Layer

**What it does**: Manages secrets and passwords

- Encrypted secrets stored in Git
- AGE encryption (modern, simple)
- Secure password generation
- Team sharing capabilities (optional)

**How it works**:
- Secrets encrypted with your AGE key
- Stored in a Git repository
- Decrypted on-demand when needed
- Never stored in plaintext

**Think of it as**: 1Password/BitWarden but as code, with Git as the backend

### 3. Chezmoi: The Dotfiles Layer

**What it does**: Manages your user-level configuration files

- Dotfiles (.bashrc, .gitconfig, etc.)
- Templating (different configs for different machines)
- Integration with Gopass for secrets
- Executable scripts for complex setup

**How it works**:
- Templates stored in Git repository
- Rendered and deployed to your home directory
- Can pull secrets from Gopass
- Supports machine-specific configurations

**Think of it as**: Terraform for your home directory

## How They Work Together

```
┌─────────────────────────────────────────────────┐
│  Bluefin (OS Layer)                             │
│  - Base OS (Fedora Atomic)                      │
│  - System packages (Wireshark, etc.)            │
│  - System configuration                         │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│  Gopass (Secrets Layer)                         │
│  - SSH keys                                     │
│  - API tokens                                   │
│  - Passwords                                    │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│  Chezmoi (Dotfiles Layer)                       │
│  - .zshrc                                       │
│  - .ssh/config                                  │
│  - Git configuration                            │
│  - Pulls SSH keys from Gopass                   │
└─────────────────────────────────────────────────┘
```

**Example Workflow**:
1. Bluefin provides the OS with SSH client installed
2. Gopass stores your SSH private key encrypted
3. Chezmoi creates `.ssh/config` and retrieves the private key from Gopass
4. Result: Fully configured SSH setup, all from code

## What We'll Build Today

By the end of this workshop, you'll have:

### Three Git Repositories

1. **Bluefin Image Repository**: Your custom OS definition
2. **Gopass Repository**: Your encrypted secrets
3. **Chezmoi Repository**: Your dotfiles configuration

### A Working System

- Custom Fedora Atomic desktop with Wireshark installed
- SSH keypair stored encrypted in Gopass
- Dotfiles (.zshrc, .ssh/config) managed by Chezmoi
- Complete disaster recovery capability

### The Skills To

- Modify your OS by editing a file and pushing to Git
- Add new packages without manual installation
- Manage secrets securely
- Deploy your environment to new machines
- Version control your entire computing setup

## Why This Matters

### For You

- **Confidence**: Breaking things isn't scary anymore
- **Productivity**: New machines set up in minutes, not days
- **Documentation**: Your config is self-documenting
- **Experimentation**: Easy to try things and roll back

### For Your Organization

- **Standardization**: Team members can share base configs
- **Onboarding**: New hires get configured machines faster
- **Compliance**: Audit trail of all configuration changes
- **DR**: Laptop stolen/broken? Back to productivity quickly

## Key Principles

As we work through the labs, keep these principles in mind:

1. **Declarative, Not Imperative**: Say "what" not "how"
2. **Version Everything**: If it's not in Git, it doesn't exist
3. **Automate Everything**: Manual steps will be forgotten
4. **Test Before Deploying**: Don't deploy untested changes
5. **Iterate**: Start simple, add complexity as needed

## What This Is Not

This workshop doesn't cover:

- **Traditional CM tools**: We're not using Ansible/Puppet/Chef
- **Enterprise fleet management**: This is for personal workstations, but could be easily extended
- **Complete dotfile libraries**: We cover principles, not exhaustive configs
- **Advanced Linux administration**: We assume basic Linux knowledge

## Ready?

Now that you understand the concepts and the goal, let's start building. We'll begin with the foundation: creating your custom OS image with BlueBuild.

## Key Takeaways

- Workstation as Code treats your laptop like production infrastructure
- Three layers: OS (Bluefin), Secrets (Gopass), Dotfiles (Chezmoi)
- Everything lives in Git repositories
- The result is reproducible, version-controlled, and automated
- Your laptop becomes cattle, not a pet

---

**Previous**: [Lab 0: Prerequisites and Setup](lab-0-prerequisites.md)
**Next**: [Lab 2: Building Your Custom OS with BlueBuild](lab-2-bluebuild.md)
