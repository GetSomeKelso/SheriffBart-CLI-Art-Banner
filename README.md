# SheriffBart CLI Banner Deployment

This portable script installs your custom ASCII art banner on any Kali Linux machine, exactly as configured in your original .zshrc.

## Features

- ✅ Automatic shell detection (bash/zsh)
- ✅ Safe backup before making changes
- ✅ Prevents duplicate installations
- ✅ Easy uninstall
- ✅ Uses tput for proper line wrapping control
- ✅ Figlet integration for subtitle
- ✅ Works on all Kali Linux systems

## Requirements

**Required dependency:**
- `figlet` - For the "Gray Wizard of the Jedi Temple" subtitle

The script will check for figlet and warn you if it's missing.

### Install figlet

```bash
sudo apt update
sudo apt install figlet
```

## Quick Start

### 1. Download the script to your new machine

```bash
# Copy the script to the machine (use scp, wget, or manually)
scp deploy_sheriffbart_banner.sh user@target-machine:~/
```

### 2. Make it executable (if needed)

```bash
chmod +x deploy_sheriffbart_banner.sh
```

### 3. Run the installation

```bash
./deploy_sheriffbart_banner.sh
```

The script will:
- Check if figlet is installed
- Detect your shell (bash/zsh)
- Backup your existing RC file
- Add the banner configuration
- Offer to reload your shell immediately

### 4. Apply changes

```bash
source ~/.bashrc
# or for zsh:
source ~/.zshrc
```

## How It Works

The banner uses several techniques to display correctly:

1. **tput rmam** - Disables line wrapping before displaying the ASCII art (prevents breaking on narrow terminals)
2. **echo "$text"** - Displays the cowboy ASCII art stored in a variable
3. **figlet** - Creates the "Gray Wizard of the Jedi Temple" subtitle in ASCII text
4. **tput smam** - Re-enables line wrapping after the banner

This matches your exact original .zshrc configuration.

## Customization

### Changing the ASCII Art

Edit the deployment script and replace the content inside the `text='...'` variable (between lines that start with `text='` and end with `'`).

### Changing the Subtitle

To change "Gray Wizard of the Jedi Temple", edit this line in the script:

```bash
figlet -f digital -c "Gray Wizard of the Jedi Temple"
```

**Options:**
- `-f digital` - Font style (try: `standard`, `slant`, `banner`, `block`, `digital`)
- `-c` - Center the text
- Change the quoted text to whatever you want

**See available fonts:**
```bash
figlet -l  # List all installed fonts
```

**Test different fonts:**
```bash
figlet -f banner "Your Text Here"
```

### Changing the Prompt

Your .zshrc uses Kali's built-in `configure_prompt()` function with the "twoline" style. The prompt is controlled by these variables in your .zshrc:

```bash
PROMPT_ALTERNATIVE=twoline
```

This gives you the classic Kali look:
```
┌──(username㉿hostname)-[directory]
└─$
```

If you want a different prompt style, you can change `PROMPT_ALTERNATIVE` to:
- `twoline` - Classic Kali two-line prompt (default)
- `oneline` - Compact single-line prompt
- `backtrack` - Red-colored BackTrack-style prompt

### Disabling the Banner Temporarily

If you want to skip the banner for a specific terminal session:

```bash
# Before opening a new terminal, set:
export SKIP_BANNER=1
```

Or add this to the banner section in your RC file:
```bash
if [ -z "$SKIP_BANNER" ]; then
    tput rmam;
    echo "$text";
    figlet -f digital -c "Gray Wizard of the Jedi Temple"
    tput smam;
fi
```

## Uninstalling

### Method 1: Edit the RC file

```bash
nano ~/.bashrc  # or ~/.zshrc
```

Delete everything between:
```bash
# SHERIFFBART_CLI_BANNER
...
# END_SHERIFFBART_BANNER
```

### Method 2: Restore from backup

```bash
# List backups
ls -la ~/.bashrc.backup.*

# Restore a backup
cp ~/.bashrc.backup.YYYYMMDD_HHMMSS ~/.bashrc
source ~/.bashrc
```

## Troubleshooting

### Banner doesn't appear

1. Check if it was added to the RC file:
```bash
grep -A 5 "SHERIFFBART_CLI_BANNER" ~/.zshrc
```

2. Make sure you sourced the file:
```bash
source ~/.zshrc
```

3. For bash users, check ~/.bashrc instead

### Subtitle doesn't display or shows an error

**Problem:** Error like "figlet: command not found"

**Solution:** Install figlet
```bash
sudo apt update && sudo apt install figlet
```

Then reload your shell:
```bash
source ~/.zshrc
```

### ASCII art looks broken or wraps incorrectly

**Problem:** The cowboy art wraps to multiple lines or looks distorted

**Possible causes:**
1. Terminal window is too narrow (needs at least 80 characters wide)
2. Font doesn't support the box-drawing characters

**Solutions:**
```bash
# Make terminal wider (resize window)
# Or use a monospace font that supports UTF-8
```

The `tput rmam` and `tput smam` commands should prevent wrapping, but very narrow terminals can still cause issues.

### Banner appears twice

You may have run the script multiple times. Edit your RC file and remove duplicate sections between `# SHERIFFBART_CLI_BANNER` and `# END_SHERIFFBART_BANNER`.

### Different figlet fonts

If "digital" font isn't available:

```bash
# List available fonts
figlet -l

# Try a different font
figlet -f standard "Gray Wizard of the Jedi Temple"
```

Edit the script to use your preferred font.

## One-Liner for Quick Deployment

If you want to deploy via SSH without file transfer:

```bash
bash <(cat << 'DEPLOY_SCRIPT'
# [paste entire deploy_sheriffbart_banner.sh contents here]
DEPLOY_SCRIPT
)
```

## Advanced: Multi-Machine Deployment

For deploying to multiple machines:

```bash
# Create a list of machines
cat > machines.txt << EOF
user@machine1
user@machine2
user@machine3
EOF

# Deploy to all
while read host; do
    echo "Deploying to $host..."
    scp deploy_sheriffbart_banner.sh $host:~/
    ssh $host 'bash ~/deploy_sheriffbart_banner.sh'
done < machines.txt
```

## Files Modified

- `~/.bashrc` or `~/.zshrc` (depending on your shell)

## Backups Created

- `~/.bashrc.backup.YYYYMMDD_HHMMSS`

## Security Note

This script only modifies your shell RC file. Review the script before running on production systems.

## Support

Created by SheriffBart - Gray Wizard of the Jedi Temple

To customize for your setup, edit the banner and prompt sections in the script.
