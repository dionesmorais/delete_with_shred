# AGENTS.md

## Project Overview
This repository provides documentation and scripts for securely deleting files using the `shred` command, integrated into the Caja file manager via context menu actions.

## Recent Changes and Updates

### 2024-06-22: Initial Documentation and Implementation
**Commit:** `44fcd0b` - Update README.md  
**Author:** Diones Alves

#### What Was Added
- **Comprehensive Documentation**: Created detailed step-by-step guide for integrating secure file deletion into Caja file manager
- **Shell Script Implementation**: Documented `delete_with_shred.sh` script that:
  - Performs secure deletion using `shred` with 5 passes
  - Zeroes out data after deletion (`-z` flag)
  - Removes the file after shredding (`-u` flag)
  - Logs all operations to `/var/log/shred.log` with timestamps and user information
  - Includes error handling and validation

#### Key Features
- **Caja Integration**: Context menu option "Shred with shred" for right-click file deletion
- **Logging System**: All deletion operations tracked with:
  - Timestamp
  - Username
  - File path
  - Success/failure status
- **Security Parameters**: 5-pass overwrite with zeros to ensure data cannot be recovered
- **User-Friendly**: Simple right-click interface within Caja file manager

#### Configuration Steps Documented
1. Installation of required tools (`caja-actions` and `shred`)
2. Script creation and permission setup
3. Log file initialization with proper permissions
4. Caja-Actions Configuration Tool setup
5. Testing and validation procedures

## Technical Details

### Script Location
- **Path**: `/usr/local/bin/delete_with_shred.sh`
- **Permissions**: Executable (`chmod +x`)

### Log File
- **Path**: `/var/log/shred.log`
- **Permissions**: `666` (read/write for all users)
- **Format**: `YYYY-MM-DD HH:MM:SS - username - message`

### Shred Parameters
- `-z`: Zero out after shredding (hide that shredding occurred)
- `-u`: Remove file after shredding
- `-n 5`: Overwrite 5 times

## Target Environment
- **File Manager**: Caja (MATE Desktop Environment)
- **Platform**: Linux-based systems
- **Required Tools**: `caja-actions`, `shred`, `bash`

## Future Considerations
- Additional file manager support (Nautilus, Thunar, etc.)
- GUI confirmation dialogs before deletion
- Enhanced logging with file size and deletion duration
- Batch deletion support for multiple files
- Configurable shred parameters via user preferences

---

*Last Updated: 2024-06-22*  
*Repository Maintainer: Diones Alves*
