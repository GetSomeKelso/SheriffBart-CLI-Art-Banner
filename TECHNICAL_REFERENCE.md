# SheriffBart Banner - Technical Reference

## Original .zshrc Configuration (Lines 259-295)

Your banner uses this exact configuration from your .zshrc file:

### 1. Banner Text Variable
```bash
text='
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣀⣀⣀⡀⠀⠀⠀⠀⠀⠀⠀⠀⢀⡤⠖⠒⠒⢦⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
[... ASCII art ...]


'
```
**Purpose:** Stores the cowboy ASCII art in a shell variable

### 2. Display Commands (Lines 292-295)
```bash
tput rmam;                                          # Line 292
echo "$text";                                       # Line 293
figlet -f digital -c "Gray Wizard of the Jedi Temple"  # Line 294
tput smam;                                          # Line 295
```

### Command Breakdown

| Command | Purpose |
|---------|---------|
| `tput rmam` | Disable automatic margins (line wrapping) |
| `echo "$text"` | Display the ASCII art from the variable |
| `figlet -f digital -c "..."` | Create ASCII text subtitle |
| `tput smam` | Re-enable automatic margins |

### Figlet Options

```bash
figlet -f digital -c "Gray Wizard of the Jedi Temple"
       │  │        │  └─ Text to display
       │  │        └─ Center the text
       │  └─ Font name (digital)
       └─ Font flag
```

### Why This Approach?

1. **tput rmam/smam** - Prevents terminal from wrapping long ASCII art lines
2. **Variable storage** - Allows easy modification of banner text
3. **figlet** - Creates professional-looking ASCII text
4. **Modular** - Easy to enable/disable or modify

## Deployment Script Changes

The updated script now matches your exact .zshrc configuration:

### What Changed
- ✅ Uses `tput rmam` and `tput smam` for line wrapping control
- ✅ Stores banner in a `text` variable (like your original)
- ✅ Uses `figlet -f digital -c` for the subtitle
- ✅ Checks for figlet dependency before installation
- ✅ Removed the hardcoded prompt (uses Kali's configure_prompt() instead)

### What Stayed the Same
- ✅ Safe backup system
- ✅ Duplicate detection
- ✅ Shell detection (bash/zsh)
- ✅ Easy uninstall

## Quick Commands

### Install figlet
```bash
sudo apt update && sudo apt install figlet
```

### Deploy banner
```bash
chmod +x deploy_sheriffbart_banner.sh
./deploy_sheriffbart_banner.sh
```

### Test figlet fonts
```bash
# List all fonts
figlet -l

# Try different fonts
figlet -f banner "Test Text"
figlet -f slant "Test Text"  
figlet -f standard "Test Text"
```

### Manually test banner display
```bash
# In your terminal
tput rmam
figlet -f digital -c "Gray Wizard of the Jedi Temple"
tput smam
```

### Check if banner is installed
```bash
grep -A 3 "SHERIFFBART_CLI_BANNER" ~/.zshrc
```

### Remove banner
```bash
# Edit file
nano ~/.zshrc

# Delete lines between:
# SHERIFFBART_CLI_BANNER
# and
# END_SHERIFFBART_BANNER
```

## Kali Zsh Prompt Configuration

Your prompt uses Kali's built-in `configure_prompt()` function:

### Current Settings (Lines 119-120)
```bash
PROMPT_ALTERNATIVE=twoline
NEWLINE_BEFORE_PROMPT=yes
```

This creates:
```
┌──(username㉿hostname)-[directory]
└─$
```

### Alternative Styles

Change `PROMPT_ALTERNATIVE` to:
- `twoline` - Two-line prompt (current/default)
- `oneline` - Compact single-line
- `backtrack` - Red BackTrack style

### Toggle Prompt Style
Press `Ctrl+P` to toggle between oneline and twoline (built into Kali's .zshrc)

## File Structure

```
~/.zshrc
├── Lines 1-258: Standard Kali configuration
├── Lines 259-291: SheriffBart banner text variable
└── Lines 292-295: Banner display commands
    ├── tput rmam (disable wrap)
    ├── echo "$text" (show banner)
    ├── figlet (show subtitle)
    └── tput smam (enable wrap)
```

## Advanced Customization

### Add Color to Figlet
```bash
figlet -f digital -c "Gray Wizard of the Jedi Temple" | lolcat
# Requires: sudo apt install lolcat
```

### Add Random Cowsay
```bash
cowsay -f dragon "Welcome, SheriffBart" | lolcat
# Requires: sudo apt install cowsay
```

### Conditional Display (Skip on SSH)
```bash
if [ -z "$SSH_CONNECTION" ]; then
    tput rmam;
    echo "$text";
    figlet -f digital -c "Gray Wizard of the Jedi Temple"
    tput smam;
fi
```

### Add System Info
```bash
tput rmam;
echo "$text";
figlet -f digital -c "Gray Wizard of the Jedi Temple"
tput smam;
echo ""
echo "System: $(uname -n) | Uptime: $(uptime -p)"
```

## Resources

- Figlet fonts: `/usr/share/figlet/`
- Figlet manual: `man figlet`
- Tput manual: `man tput`
- Kali zsh guide: `/usr/share/doc/zsh/examples/zshrc`

---
**SheriffBart** - Gray Wizard of the Jedi Temple
