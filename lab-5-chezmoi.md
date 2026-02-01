# Lab 5: Managing Dotfiles with Chezmoi

## Overview

In this lab, you'll use Chezmoi to manage your dotfiles as code. You'll create templated configuration files, integrate with Gopass to retrieve secrets, and set up automated deployment of your environment. We'll configure `.zshrc`, `.ssh/config`, and deploy SSH keys from Gopass.

## Time Required

45-60 minutes

## Learning Objectives

- Understand Chezmoi's approach to dotfile management
- Install and initialize Chezmoi
- Create managed dotfiles (.zshrc)
- Use Chezmoi templates with variables
- Integrate Chezmoi with Gopass
- Deploy SSH configuration and keys from Gopass
- Back up dotfiles to GitHub
- Understand the apply workflow

## Prerequisites

- Completed Lab 4 (Gopass set up with SSH keys)
- Running in your Bluefin VM (or toolbox)
- GitHub account

## Understanding Chezmoi

### What is Chezmoi?

Chezmoi manages your dotfiles across multiple machines:
- **Templates**: Dotfiles can vary by machine (work vs. home)
- **Secret integration**: Pull secrets from password managers
- **Version control**: Store dotfiles in Git
- **State management**: Knows what's deployed vs. what's in source
- **Script support**: Run scripts before/after applying

### How It Works

```
Source State (Git repository)
         ↓
  Chezmoi Templates
         ↓
   Target State (evaluated templates)
         ↓
  Destination State (your home directory)
```

### Key Concepts

- **Source directory**: `~/.local/share/chezmoi/` - where templates live
- **Target directory**: `~/` - where files are deployed (your home)
- **Template data**: Variables used in templates
- **Scripts**: Automation before/after deployment

### File Naming Convention

Chezmoi uses prefixes to determine how to handle files:

- `dot_bashrc` → `.bashrc`
- `dot_config/` → `.config/`
- `private_dot_ssh/` → `.ssh/` (with restrictive permissions)
- `executable_script.sh` → `script.sh` (with +x)
- `encrypted_secret` → `secret` (encrypted in repo)

For more details, please refer to: https://www.chezmoi.io/user-guide/manage-different-types-of-file/#manage-part-but-not-all-of-a-file

## Step 1: Install Chezmoi

### 1.1 Install as part of your custom image

As with gopass, as this will be part of my workflow, I choose to install it as part of my custom image, and we actually did this in advance to save time in lab 2 (see `recipe.yml`):

```yaml
  - type: dnf
    ...
    install:
      packages:
        ...
        - gopass     # We'll need this for lab 4
        - age        # We'll need this for lab 4
        - chezmoi    # We'll need this for lab 5
```

### 1.2 Install in toolbox

If you're using toolbox, continue using the toolbox from Lab 4:

```bash
# Enter toolbox (if not already in it)
toolbox enter workshop

# Install chezmoi
sudo dnf install -y chezmoi

# Verify installation
chezmoi --version
```

### 1.3 Install using Linuxbrew

As a third option, you can install chezmoi using Linuxbrew if you wish, using:

```bash
brew install chezmoi
```

As with gopass, this will install it in user space, and you will need to install it manually on every machine you build.

### 1.4 Understand Chezmoi Commands

```bash
# Initialize chezmoi
$ chezmoi init

# Add a file to chezmoi
$ chezmoi add ~/.bashrc

# See what would change
$ chezmoi diff

# Apply changes
$ chezmoi apply

# Edit a file
$ chezmoi edit ~/.bashrc

# Update from source
$ chezmoi update
```

## Step 2: Initialize Chezmoi

### 2.1 Initialize Local Repository

```bash
# Initialize chezmoi
$ chezmoi init

# This creates ~/.local/share/chezmoi/
$ ls -la ~/.local/share/chezmoi/
```

### 2.2 Navigate to Source Directory

```bash
# Go to chezmoi source directory
$ chezmoi cd

# You will note that the directory is already initialized as a git working copy
$ git status
```

### 2.3 Create Configuration File

Chezmoi can use a configuration file for template variables:

```bash
# Create chezmoi config
chezmoi edit-config
```

Add the following (replace with your details):

```toml
[data]
    email = "your.email@example.com"
    name = "Your Name"
    github_username = "yourusername"
    editor = ""
```

Save and exit.

This creates `~/.config/chezmoi/chezmoi.toml` with your personal data.

## Step 3: Create Your First Dotfile (.zshrc)

### 3.1 Create .zshrc Template

```bash
# Create .zshrc in chezmoi
$ chezmoi add --template ~/.zshrc

# This might fail if .zshrc doesn't exist, so let's create it:
$ cat > ~/.local/share/chezmoi/dot_zshrc.tmpl << 'EOF'
# ZSH Configuration - Managed by Chezmoi
# This file is generated from a template

# Set up the prompt
autoload -Uz promptinit
promptinit
prompt adam1

# History configuration
HISTFILE=~/.zsh_history
HISTSIZE=10000
SAVEHIST=10000
setopt SHARE_HISTORY

# Aliases - Personal preferences
alias ll='ls -lah'
alias la='ls -A'
alias l='ls -CF'

# Git aliases
alias gs='git status'
alias ga='git add'
alias gc='git commit'
alias gp='git pull'
alias gps='git push'
alias gd='git diff'
alias gl='git log --oneline --graph --decorate'

# System aliases
alias update-system='rpm-ostree upgrade'
alias ...='cd ../..'
alias ....='cd ../../..'

# Environment variables
export EDITOR=vim
export VISUAL=vim
export PAGER=less

# Greeting
echo "Welcome back, {{ .name }}!"
echo "Email: {{ .email }}"
echo "System: $(uname -n)"

eval "$(starship init zsh)"
EOF
```

### 3.2 Understanding the Template

Notice the template variables:
- `{{ .name }}` - Replaced with data from chezmoi.toml
- `{{ .email }}` - Your email from config

### 3.3 Preview the Result

```bash
# See what the file would look like
$ chezmoi cat ~/.zshrc
```

You should see your name and email filled in!

### 3.4 Apply the Configuration

```bash
# Apply .zshrc to your home directory
$ chezmoi apply ~/.zshrc

# Verify it was created
$ cat ~/.zshrc

# If your current shell is zsh, source it to use immediately
$ source ~/.zshrc

# Else let's change the default shell to zsh and the run zsh:
$ sudo usermod -s $(which zsh) $USER
$ zsh # Or logout and back in
```

You should see your welcome message!

## Step 4: Create SSH Configuration

### 4.1 Create .ssh Directory

```bash
# Add .ssh directory with proper permissions
$ chezmoi add --template ~/.ssh/config
```

**IMPORTANT** If `~/.ssh/config` doesn't exist, we must create it before `chezmoi add` will work:

```bash
# Create SSH config directory (with private_ prefix for permissions)
$ mkdir -p ~/.local/share/chezmoi/private_dot_ssh

# Create SSH config template
$ cat > ~/.local/share/chezmoi/private_dot_ssh/config << 'EOF'
# SSH Configuration - Managed by Chezmoi
# This file is generated from a template

# Default settings
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
    AddKeysToAgent yes
    IdentityFile ~/.ssh/workshop_id_ed25519

# GitHub
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/workshop_id_ed25519
    IdentitiesOnly yes

# Example: Add your own servers
# Host myserver
#     HostName example.com
#     User {{ .github_username }}
#     IdentityFile ~/.ssh/workshop_id_ed25519
EOF
```

### 4.2 Apply SSH Config

```bash
# Apply SSH configuration
$ chezmoi apply ~/.ssh/config

# Verify
$ cat ~/.ssh/config
$ ls -ld ~/.ssh
# Should show drwx------ (600 permissions) due to private_ prefix
```

## Step 5: Integrate with Gopass

Now for the magic: using Gopass to retrieve secrets in Chezmoi templates.

### 5.1 Test Gopass Integration

First, verify Gopass is accessible:

```bash
# List secrets
$ gopass ls

# You should see your SSH keys from Lab 4
```

### 5.2 Create SSH Key Template

We'll create a template that retrieves the SSH private key from Gopass:

```bash
# Create private key template
$ cat > ~/.local/share/chezmoi/private_dot_ssh/private_workshop_id_ed25519.tmpl << 'EOF'
{{- /* Retrieve SSH private key from Gopass */ -}}
{{ gopassRaw "ssh/workshop_private_key" }}
EOF
```

### 5.3 Create SSH Public Key Template

```bash
# Create public key template
$ cat > ~/.local/share/chezmoi/private_dot_ssh/workshop_id_ed25519.pub.tmpl << 'EOF'
{{- /* Retrieve SSH public key from Gopass */ -}}
{{ gopassRaw "ssh/workshop_public_key" }}
EOF
```

### 5.4 Understanding the Templates

- `{{ gopassRaw "ssh/workshop_private_key" }}`
  - Uses the `gopassRaw` function of chezmoi to get the raw secret data (see: https://www.chezmoi.io/reference/templates/gopass-functions/gopassRaw/)
  - Captures output and inserts into file

- `.tmpl` extension: Tells Chezmoi this is a template
- `private_` prefix: Sets file permissions to 600
- File will be created as `~/.ssh/workshop_id_ed25519`

### 5.5 Preview SSH Keys

Whenever you start rendering templates that contain gopass secrets in chezmoi, you will be prompted for your passphrase for your gopass repo - once per secret. This is normal. 

```bash
# Preview what the private key will look like
$ chezmoi cat ~/.ssh/workshop_id_ed25519

# Preview public key
$ chezmoi cat ~/.ssh/workshop_id_ed25519.pub
```

You should see your actual SSH keys!

### 5.6 Apply SSH Keys

```bash
# Apply SSH keys
$ chezmoi apply ~/.ssh/

# Verify files were created
$ ls -la ~/.ssh/

# Check permissions
$ ls -l ~/.ssh/workshop_id_ed25519
# Should be -rw------- (600)
```

### 5.7 Test SSH Key

To test the SSH key, we will need to add the SSH public key we created to Github. You can either add it to your account temporarily if you feel comfortable:

```bash
# Display public key
$ cat ~/.ssh/workshop_id_ed25519.pub

# Copy this and add to GitHub:
# GitHub → Settings → SSH and GPG keys → New SSH key
```

Alternatively skip ahead to section 8.1 and create the git repository for our chezmoi code, and then add this public key as a Deploy Key for this repo only (refer to https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys#deploy-keys for more help)

In either case, you should then be able to perform the following test:

```bash
# Test the SSH key with GitHub
$ ssh -T git@github.com -i ~/.ssh/workshop_id_ed25519

# You should see:
# Hi yourusername! You've successfully authenticated...
```

## Step 6: Advanced Templates

Let's add some conditional logic to demonstrate Chezmoi's power.

### 6.1 Create a Git Config

```bash
$ cat > ~/.local/share/chezmoi/dot_gitconfig.tmpl << 'EOF'
# Git Configuration - Managed by Chezmoi

[user]
    name = {{ .name }}
    email = {{ .email }}

[core]
    editor = {{ get . editor | default "vim" }}
    pager = less

[init]
    defaultBranch = main

[pull]
    rebase = false

[push]
    default = simple
    autoSetupRemote = true

[alias]
    st = status
    co = checkout
    ci = commit
    br = branch
    unstage = reset HEAD --
    last = log -1 HEAD
    visual = log --oneline --graph --decorate --all

[color]
    ui = auto

{{- if eq .chezmoi.os "linux" }}
# Linux-specific settings
[credential]
    helper = store
{{- end }}
EOF
```

### 6.2 Understanding Conditional Logic

- `{{ .editor | default "vim" }}` - Use variable or default (note - variable **MUST** exist first even if blank)
- `{{- if eq .chezmoi.os "linux" }}` - Conditional based on OS
- `.chezmoi.os` - Built-in variable from Chezmoi

### 6.3 Apply Git Config

```bash
# Apply git config
$ chezmoi apply ~/.gitconfig

# Verify
$ cat ~/.gitconfig
$ git config --list
```

## Step 7: Manage Existing Files

### 7.1 Add Existing Files to Chezmoi

If you have existing dotfiles:

```bash
# Add an existing file
$ chezmoi add ~/.bashrc

# Add entire directory
$ chezmoi add ~/.config/htop/
```

### 7.2 Edit Files Through Chezmoi

Once a file is managed by Chezmoi, edit it through Chezmoi:

```bash
# Edit .zshrc through chezmoi
$ chezmoi edit ~/.zshrc

# This opens the SOURCE file (the template)
# Make changes, save, and exit

# Apply changes
$ chezmoi apply ~/.zshrc
```

### 7.3 View Differences

```bash
# See what would change
$ chezmoi diff

# See what would change for a specific file
$ chezmoi diff ~/.zshrc
```

## Step 8: Back Up to GitHub

### 8.1 Create GitHub Repository

On GitHub:
1. Go to https://github.com/new
2. Repository name: `dotfile-store`
3. Description: "My dotfiles managed by Chezmoi"
4. Visibility: Private
5. Do NOT initialize with README
6. Click "Create repository"

### 8.2 Commit Your Dotfiles

```bash
# Go to chezmoi source directory
$ chezmoi cd

# Check what we have
$ ls -la

# Create .gitignore to exclude sensitive files if needed
$ cat > .gitignore << 'EOF'
# Don't commit these even though they're templates
# (extra safety)
EOF

# Add all files
$ chezmoi git add .

# Commit
$ chezmoi git -- commit -m "Initial dotfiles configuration

- ZSH configuration with aliases
- SSH configuration
- SSH keys from Gopass integration
- Git configuration with templates
"
```

**NOTE** the use of `--` in the above command - you can use most `git` commands within `chezmoi` in the usual manner, and this is shorthand for changing to the working copy and then performing the `git` command, and then returning to your current directory! However we must specify `--` to prevent chezmoi from parsing further command line switches as its own, which it will do with the `-m` intended for `git commit` above. 

### 8.3 Push to GitHub

```bash
# Add remote (replace YOUR_USERNAME) - also we assume here you've added your workshop key to your Github account 
# or as a deploy key for the dotfile-store repository
$ export GIT_SSH_COMMAND="ssh -i ~/.ssh/workshop_id_ed25519 -o IdentitiesOnly=yes"
$ chezmoi git remote add origin git@github.com:YOUR_USERNAME/dotfile-store.git

# Push to GitHub
$ chezmoi git -- push -u origin main

# Authenticate with GitHub token
```

### 8.4 Verify on GitHub

Check your repository on GitHub - you should see:
- `dot_zshrc`
- `dot_gitconfig.tmpl`
- `private_dot_ssh/`
- `.gitignore`
- ...and any other files you optionally added

## Step 9: The Complete Workflow

### 9.1 Making Changes

```bash
# Edit a file
$ chezmoi edit ~/.zshrc

# See what changed
$ chezmoi diff

# Apply changes
$ chezmoi apply

# Commit and push
$ chezmoi git add .
$ chezmoi git -- commit -m "Update zshrc aliases"
$ chezmoi git push
```

### 9.2 Deploying to a New Machine

This is the real power - on a NEW machine:

```bash
# Install chezmoi and initialize from your repo
$ sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply git@github.com:YOUR_USERNAME/dotfile-store.git
(see: https://www.chezmoi.io/install/#one-line-binary-install)

# Or if chezmoi is installed or you prefer a package based install:
$ chezmoi init git@github.com:YOUR_USERNAME/dotfile-store.git
$ chezmoi apply
```

This:
1. Clones your dotfiles repository
2. Evaluates all templates
3. Retrieves secrets from Gopass
4. Deploys everything to your home directory

**That's it!** Your entire environment is configured.

You can test this in the toolbox we set up previous if you wish:

```bash
$ toolbox enter workshop-recovery
$ sudo dnf -y install chezmoi
$ sudo cp ~/.ssh/workshop_id_ed25519 /home/recovery/.ssh/
$ sudo chown recovery:recovery /home/recovery/.ssh/workshop_id_ed25519
$ sudo su - recovery

$ export GIT_SSH_COMMAND="ssh -i ~/.ssh/workshop_id_ed25519 -o IdentitiesOnly=yes"
$ chezmoi init git@github.com:YOUR_USERNAME/dotfile-store.git

$ cat > ~/.config/chezmoi/chezmoi.toml << EOF
[data]
    email = "your.email@example.com"
    name = "Your Name"
    github_username = "yourusername"
    editor = ""
EOF

$ chezmoi apply
```

**NOTE** in the above you'll see that `chezmoi.toml` lives outside the git repository. This is by design as these variables might change from host to host. If you want to create the configuration file on your new hosts automatically, it is worth following the guide here: https://www.chezmoi.io/user-guide/setup/#create-a-config-file-on-a-new-machine-automatically

### 9.3 Updating

```bash
# Pull latest changes from Git and apply
$ chezmoi update

# Or separately:
$ chezmoi git pull
$ chezmoi apply
```

## Step 10: Verify Your Setup

### 10.1 Check Managed Files

```bash
# List all managed files
$ chezmoi managed

# Should show:
# .gitconfig
# .zshrc
# .ssh/config
# .ssh/workshop_id_ed25519
# .ssh/workshop_id_ed25519.pub
```

### 10.2 Test SSH Configuration

```bash
# Test SSH to GitHub
$ ssh -T git@github.com

# Should use your deployed SSH key automatically
```

### 10.3 Test ZSH Configuration

```bash
# Open a new shell
$ zsh

# Test aliases
$ ll  # Should work
$ gs  # Should be git status

# Check environment
$ echo $EDITOR  # Should be vim
```

### 10.4 Verify Git Configuration

```bash
# Check git config
$ git config --global user.name
$ git config --global user.email

# Should match your template values
```

## Advanced Chezmoi Features

### Using Scripts

Chezmoi can run scripts before/after applying:

```bash
# Create a run_once script (runs once ever)
$ cat > ~/.local/share/chezmoi/run_once_install-packages.sh << 'EOF'
#!/bin/bash
# Install packages on first chezmoi apply

echo "Installing additional packages..."
# Example: flatpak install --user -y flathub org.gimp.GIMP
EOF

$ chmod +x ~/.local/share/chezmoi/run_once_install-packages.sh
```

Scripts prefixes:
- `run_` - Runs every apply
- `run_once_` - Runs once (tracked by Chezmoi)
- `run_before_` - Runs before apply
- `run_after_` - Runs after apply

### Machine-Specific Configuration

```bash
# In templates, use .chezmoi variables:
{{ if eq .chezmoi.hostname "workstation" }}
# Work-specific config
{{ else }}
# Personal config
{{ end }}
```

## Troubleshooting

### Gopass command not found in template

**Error**: Template execution fails with `gopass: command not found`

**Solution**:
```bash
# Ensure gopass is in PATH
$ which gopass

# If in toolbox, make sure templates run in same environment
# Or install gopass system-wide
```

### SSH key permissions wrong

**Error**: SSH refuses to use key (permissions too open)

**Solution**:
```bash
# Ensure using private_ prefix
# File should be: private_dot_ssh/private_workshop_id_ed25519.tmpl

# Or fix manually:
$ chmod 600 ~/.ssh/workshop_id_ed25519
```

### Template variables not expanding

**Error**: Seeing literal `{{ .name }}` in files

**Solution**:
```bash
# Ensure file has .tmpl extension for templates
# Or configure in .chezmoiignore

# Check config
$ cat ~/.config/chezmoi/chezmoi.toml
```

### Can't push to GitHub

**Solution**:
```bash
# Use HTTPS with token
$ git remote set-url origin git@github.com:YOUR_USERNAME/dotfile-store.git

# Or set up SSH authentication properly
```

## Security Considerations

### What to Commit to Git

**Safe to commit:**
- Templates (they don't contain secrets)
- File structure
- Scripts
- Configuration with template variables

**Never commit:**
- Actual secrets (use Gopass integration instead)
- Unencrypted private keys
- API tokens
- Passwords

### Using Templates for Secrets

Always use templates with Gopass for secrets:

```
✗ Bad: Private key directly in file
✓ Good: {{ gopassRaw "ssh/key" }}
```

### Encrypted Files

Chezmoi also has its own builtin encryption, though here we'll stick to rendering templates using gopass data - however the below is provided for awareness and for participants to experiment with by themselves:

```bash
# Encrypt sensitive files in Git
$ chezmoi add --encrypt sensitive-file
```

## Common Chezmoi Commands

```bash
# Initialize
$ chezmoi init [repo]

# Add file to chezmoi
$ chezmoi add FILE

# Edit a managed file
$ chezmoi edit FILE

# See what would change
$ chezmoi diff

# Apply changes
$ chezmoi apply

# Apply specific file
$ chezmoi apply FILE

# Update from Git
$ chezmoi update

# List managed files
$ chezmoi managed

# Remove file from chezmoi
$ chezmoi forget FILE

# Execute template and show output
$ chezmoi execute-template "{{ .chezmoi.hostname }}"

# Change to source directory
$ chezmoi cd
```

## Key Takeaways

- Chezmoi manages dotfiles as templates with variables
- Templates can pull secrets from Gopass securely
- File naming convention controls permissions and behavior
- Everything is version controlled in Git
- Deploying to a new machine is one command
- Templates support conditional logic for different machines
- Scripts can automate setup tasks
- The source directory contains templates, not actual files

## Verification Checklist

Before moving to the next lab:

- [ ] Chezmoi installed and initialized
- [ ] Created .zshrc with template variables
- [ ] Created .ssh/config
- [ ] SSH keys deployed from Gopass integration
- [ ] Git configuration created with templates
- [ ] All dotfiles backed up to GitHub repository
- [ ] Can successfully apply dotfiles with `chezmoi apply`
- [ ] Understand the difference between source and target state
- [ ] Tested SSH authentication with deployed keys

## Next Steps

Fantastic! You now have your entire user environment as code. In the final lab, we'll bring everything together and demonstrate the complete "Workstation as Code" workflow.

---

**Previous**: [Lab 4: Managing Secrets with Gopass](lab-4-gopass.md)
**Next**: [Lab 6: Putting It All Together](lab-6-conclusion.md)
