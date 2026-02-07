# Troubleshooting

Common issues and solutions for DFBU.

## Installation Issues

### AppImage Won't Launch

**Symptoms**: Double-clicking does nothing, no window appears

**Solutions**:

1. **Check Executable Permission**:
   ```bash
   chmod +x DFBU-x86_64.AppImage
   ```

2. **Run from Terminal** to see errors:
   ```bash
   ./DFBU-x86_64.AppImage
   ```

3. **Install libfuse2** (required for AppImage):
   ```bash
   # Ubuntu/Debian
   sudo apt install libfuse2
   
   # Fedora
   sudo dnf install fuse-libs
   
   # Arch
   sudo pacman -S fuse2
   ```

### Qt Platform Plugin Errors

**Symptoms**: "Could not find the Qt platform plugin 'xcb'"

**Solutions**:

```bash
# Ubuntu/Debian
sudo apt install libxcb-xinerama0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1

# Fedora
sudo dnf install qt6-qtbase xcb-util-*
```

### OpenGL/EGL Errors

**Symptoms**: "EGL display not available" or black window

**Solutions**:

```bash
# Ubuntu/Debian
sudo apt install libegl1 libgl1 libglu1-mesa

# Fedora
sudo dnf install mesa-libEGL mesa-libGL
```

## Backup Issues

### Backup Fails to Start

**Symptoms**: Click Backup button, nothing happens

**Diagnostics**:
1. Check log pane for error messages
2. Verify configuration loaded (dotfile table populated)
3. Ensure at least one dotfile selected

**Solutions**:
- Click "Load Config" button to reload configuration
- Check "Validate Config" for YAML syntax errors
- Verify backup paths exist and are writable

### Permission Denied Errors

**Symptoms**: "Permission denied" in log pane

**Cause**: Insufficient permissions for source or destination paths

**Solutions**:

1. **Check Source Permissions**:
   ```bash
   ls -la ~/.bashrc
   ```

2. **Check Destination Permissions**:
   ```bash
   ls -ld ~/backups/mirror
   ```

3. **Fix Ownership**:
   ```bash
   sudo chown -R $USER:$USER ~/backups
   ```

4. **Fix Permissions**:
   ```bash
   chmod -R u+rwX ~/backups
   ```

### Disk Full Errors

**Symptoms**: "No space left on device"

**Diagnostics**:
```bash
df -h ~/backups
```

**Solutions**:
- Free space on destination drive
- Reduce `max_archives` in settings
- Delete old backups manually
- Change destination to larger drive
- Enable .dfbuignore to exclude large files

### Files Not Being Backed Up

**Symptoms**: Some files missing from backup

**Diagnostics**:
1. Check if files are excluded (unchecked in table)
2. Verify source paths exist
3. Check .dfbuignore patterns
4. Review log pane for skip messages

**Solutions**:
- Ensure dotfiles are checked (not excluded)
- Click "Hide Missing" to show missing source files
- Review .dfbuignore for overly broad patterns
- Check verbose logging for detailed skip reasons

## Configuration Issues

### Configuration Won't Load

**Symptoms**: "Failed to load configuration" error

**Diagnostics**:
1. Click "Validate Config" button
2. Check YAML syntax errors
3. Verify file permissions

**Solutions**:

1. **Validate YAML Syntax**:
   ```bash
   python3 -c "import yaml; yaml.safe_load(open('~/.config/dfbu/settings.yaml'))"
   ```

2. **Check File Permissions**:
   ```bash
   ls -l ~/.config/dfbu/*.yaml
   ```

3. **Restore Default Configuration**:
   ```bash
   # Backup existing
   mv ~/.config/dfbu ~/.config/dfbu.backup
   
   # Relaunch DFBU to generate defaults
   ./DFBU-x86_64.AppImage
   ```

### Configuration Validation Fails

**Symptoms**: Validation errors reported

**Common Errors**:

**Missing Required Fields**:
```
Error: Missing required field 'paths' in dotfile entry 'Bash'
```
**Solution**: Add `path` or `paths` field to dotfile entry

**Invalid YAML Syntax**:
```
Error: YAML syntax error at line 15: unexpected ':'
```
**Solution**: Check YAML indentation and syntax at reported line

**Invalid Values**:
```
Error: compression_level must be between 1 and 9, got 15
```
**Solution**: Correct invalid option values

## Restore Issues

### Restore Fails

**Symptoms**: Restore operation completes but files not restored

**Diagnostics**:
1. Check log pane for errors
2. Verify destination paths exist
3. Check file permissions

**Solutions**:
- Ensure parent directories exist
- Check write permissions on destination
- Verify backup contains expected files
- Review pre-restore backup for safety

### Can't Find Backup to Restore

**Symptoms**: Restore tab shows "No backups found"

**Diagnostics**:
1. Verify mirror_dir or archive_dir paths
2. Check directory contents
3. Ensure backups were created successfully

**Solutions**:
- Navigate to backup directory manually
- Check Configuration tab for correct paths
- Execute test backup to verify functionality

## Performance Issues

### Backup Takes Too Long

**Symptoms**: Backup runs for extended time

**Diagnostics**:
1. Check total size being backed up
2. Review number of files
3. Monitor disk I/O
4. Check compression level

**Solutions**:
- Reduce compression level (9 → 5 or lower)
- Enable .dfbuignore to exclude large files
- Disable hash verification for speed
- Use SSD for destination if possible

### UI Freezes During Operations

**Symptoms**: UI becomes unresponsive

**Cause**: Should not happen - operations use worker threads

**Solutions**:
- Report as bug with steps to reproduce
- Check system resources (RAM, CPU)
- Try with smaller backup selection

## Verification Issues

### Verification Fails

**Symptoms**: "Backup verification failed" error

**Common Causes**:
1. Files modified during backup
2. Disk errors
3. Insufficient permissions
4. Network issues (remote destinations)

**Solutions**:

1. **Retry Backup**:
   - Close applications that might modify files
   - Execute backup again

2. **Check Disk Health**:
   ```bash
   sudo smartctl -a /dev/sda
   ```

3. **Disable Hash Verification**:
   - If only hash verification fails
   - Size verification may be sufficient

### Hash Mismatches

**Symptoms**: Size matches but hash verification fails

**Possible Causes**:
- File modified during backup
- Disk corruption
- Network transmission errors (remote backup)

**Solutions**:
- Re-run backup with applications closed
- Check disk integrity
- Disable hash verification if consistent failures

## Profile Issues

### Profile Won't Load

**Symptoms**: Error loading profile

**Diagnostics**:
1. Check profiles.yaml syntax
2. Verify profile exists
3. Check for circular dependencies

**Solutions**:
- Validate profiles.yaml syntax
- Delete and recreate problematic profile
- Check profile references valid dotfiles

## Size Warning Issues

### Size Warnings for Small Files

**Symptoms**: Warnings for files below threshold

**Cause**: Misconfigured thresholds or accumulated size

**Solutions**:
- Check size threshold settings
- Review size warning dialog details
- Adjust thresholds in Configuration tab

### No Size Warnings for Large Files

**Symptoms**: Large files backed up without warning

**Diagnostics**:
1. Check "Enable Size Check" is enabled
2. Verify threshold values
3. Check .dfbuignore patterns

**Solutions**:
- Enable size check in Configuration tab
- Lower threshold values if needed
- Review .dfbuignore for exclusions

## Error Recovery

### Recovery Dialog Options

**Retry**: Attempt operation again (for transient failures)
**Skip**: Skip problematic file, continue with others
**Abort**: Cancel entire operation

**When to Use**:
- **Retry**: Network errors, temporary permission issues
- **Skip**: Non-critical files, known problematic paths
- **Abort**: Critical errors, unexpected failures

### Manual Recovery

**Restore from Safety Backup**:
```bash
cd ~/.local/share/dfbu/restore-backups/
ls -lt  # Find most recent backup
cp -r restore-backup-YYYYMMDD-HHMMSS/* ~/
```

**Restore Configuration**:
```bash
# From export
cp ~/config-export/*.yaml ~/.config/dfbu/

# From backup
cp ~/.config/dfbu.backup/*.yaml ~/.config/dfbu/
```

## Debugging

### Enable Debug Logging

**Via Environment Variable**:
```bash
DFBU_DEBUG=1 ./DFBU-x86_64.AppImage
```

**Via Configuration**:
- Enable verbose logging in log pane
- Check ~/.config/dfbu/dfbu.log (if implemented)

### Collect Diagnostic Information

For bug reports, collect:

1. **DFBU Version**:
   ```bash
   ./DFBU-x86_64.AppImage --version
   ```

2. **System Information**:
   ```bash
   uname -a
   lsb_release -a
   ```

3. **Configuration Files**:
   ```bash
   cat ~/.config/dfbu/settings.yaml
   cat ~/.config/dfbu/dotfiles.yaml
   ```

4. **Error Messages**: Copy from log pane

5. **Steps to Reproduce**: Detailed sequence of actions

## Getting Help

If issues persist:

1. **Check FAQ**: [FAQ](FAQ) for common questions
2. **Search Issues**: [GitHub Issues](https://github.com/L3DigitalNet/DFBU-Dotfiles-Backup-Utility/issues)
3. **Ask Community**: [GitHub Discussions](https://github.com/L3DigitalNet/DFBU-Dotfiles-Backup-Utility/discussions)
4. **Report Bug**: [New Issue](https://github.com/L3DigitalNet/DFBU-Dotfiles-Backup-Utility/issues/new)

Include diagnostic information from [Debugging](#debugging) section.

---

**Navigation**: [Home](Home) | [User Guide](User-Guide) | [FAQ](FAQ) | [Installation](Installation)
