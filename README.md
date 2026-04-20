# omni-bin
Directory structure and scripts to migrate common user extensions on machines

## Instructions

> Move your JARs to ~/bin/jars/.

> Replace your aliases with extensionless bash scripts in ~/bin.

> Add export PATH="$HOME/bin:$PATH" to your .bashrc or .bash_profile.

This approach is essentially creating a **Dotfiles** or **Environment Bootstrap** repository. By mimicking the structure of a home directory, you make it incredibly easy to symlink or copy files into place on a new machine.

### 1. Repository Name Suggestions
You want something that reflects the "Foundry" or "Tooling" nature of your work without being generic.
* **`foundry-env`**: Connects to your "TraceFoundry" and "Foundation" naming conventions.
* **`dev-home`**: Simple, direct, and implies the contents.
* **`omni-bin`**: Highlights the cross-OS nature and the primary "bin" functionality.
* **`fs-base`**: Short for "Foundry System Base" or "FileSystem Base."

---

### 2. File Layout
Using a `home/` directory as the root of your "installation" is a classic, clean way to organize this.

```text
foundry-env/
├── home/                   # Mirrors your actual $HOME directory
│   ├── bin/                # Your dispatcher and helper scripts
│   │   └── f               # The "Subcommand Dispatcher" script
│   ├── .config/            # Configs for utilities (if any)
│   ├── .local/
│   │   └── share/
│   │       └── foundry/    # Where the actual .jar files live
│   │           ├── trace-foundry.jar
│   │           └── source-lens.jar
│   ├── .bash_profile       # Git Bash specific login setup
│   └── .bashrc             # Shell aliases and PATH exports
├── install.sh              # Unix/Git Bash install script (symlinks files)
├── install.ps1             # Windows PowerShell install script
└── README.md               # Quick instructions for new machines
```

---

### 3. Making it "OS Agnostic"
To ensure this works whether you are on Windows (Git Bash) or a pure Linux box, your dispatcher script (`f`) needs to resolve paths dynamically.

**Updated `f` Dispatcher (inside `home/bin/`):**
```bash
#!/bin/bash

# Resolve the directory where the JARs live relative to this script
# This works regardless of where 'home' is actually located
JAR_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.local/share/foundry" && pwd)"

SUBCOMMAND=$1
shift

case "$SUBCOMMAND" in
    trace)
        java -jar "$JAR_DIR/trace-foundry.jar" "$@"
        ;;
    map)
        java -jar "$JAR_DIR/source-lens.jar" "$@"
        ;;
    *)
        echo "Usage: f [trace|map]"
        exit 1
        ;;
esac
```

---

### 4. Implementation Strategy: The "Bootstrap" script
Instead of manually copying files, include a simple `install.sh` in the root of the repo. Since you are comfortable with the command line, this script can automate the setup using **symbolic links**.

> **Note:** In Git Bash on Windows, symbolic links can be tricky depending on permissions, so a "Copy if Windows, Link if Linux" approach is often safest.

**Example `install.sh` snippet:**
```bash
#!/bin/bash
# Get the absolute path of the repo
REPO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

# Ensure ~/bin exists
mkdir -p "$HOME/bin"
mkdir -p "$HOME/.local/share/foundry"

# Create links or copy the dispatcher
ln -sf "$REPO_ROOT/home/bin/f" "$HOME/bin/f"

# Sync the JARs
cp "$REPO_ROOT/home/.local/share/foundry/"*.jar "$HOME/.local/share/foundry/"

echo "Installation complete. Ensure ~/bin is in your PATH."
```

### 5. Why this works for you
* **Cleanliness:** Your actual `$HOME` directory doesn't get cluttered with random JARs; they stay tucked away in `.local/share`.
* **Version Control:** When you update a JAR or add a new subcommand to `f`, you just `git commit` and `git pull` on your other machines.
* **No Dashes:** Your typing flow stays fast with `f trace` or `f map`.


