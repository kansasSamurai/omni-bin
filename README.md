# omni-bin
Directory structure and scripts to migrate common user extensions on machines

```plain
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

## Instructions

> Move your JARs to ~/bin/jars/.

> Replace your aliases with extensionless bash scripts in ~/bin.

> Add export PATH="$HOME/bin:$PATH" to your .bashrc or .bash_profile.

