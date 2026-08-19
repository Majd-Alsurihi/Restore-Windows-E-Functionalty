# Restore Windows E Functionality

This repository contains Windows Registry patch files used to restore the default behavior of Windows Explorer and the standard Win+E / folder-opening actions.

## What this repo does

Some custom shell tweaks or third-party tools can override the default folder actions and Windows Explorer behavior. These registry files reset those changes back to the normal Windows defaults.

## Included files

### [RestoreRegistery.reg](RestoreRegistery.reg)
Resets the default `open` and `explore` commands for folders and removes the `DelegateExecute` override used by custom handlers.

### [RestoreRegisteryOfWindowsE.reg](RestoreRegisteryOfWindowsE.reg)
Removes the custom `opennewwindow` command associated with a modified Win+E / Explorer behavior.

## How to use

1. Back up your Windows Registry before making changes.
2. Double-click the `.reg` file you want to restore.
3. Confirm the registry import prompt.
4. Restart Explorer or log off and back on if needed.

## Important note

Editing the registry can affect system behavior. Use these files only if you are sure you want to restore the default Windows Explorer behavior.

## Disclaimer

This project is provided as-is for troubleshooting and restoration purposes. Use it at your own risk.
