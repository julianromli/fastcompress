# FastCompress - AI Agent Development Guide

## Project Overview

**FastCompress v1.0** - Interactive video compression tool using FFmpeg  
**Author:** Faiz Intifada  
**Technology:** PowerShell 5.1+ / PowerShell 7+  
**Platform:** Windows 10+  

### Core Features
- ✅ Auto-detect video files in current directory
- ✅ Interactive file selection with arrow key navigation
- ✅ Real-time search/filter functionality
- ✅ Multiple compression presets (High/Medium/Low/Custom)
- ✅ Automatic FFmpeg download and installation
- ✅ Animated progress indicators
- ✅ Detailed compression statistics
- ✅ Professional terminal UI with ANSI colors

### Key Technologies
- **PowerShell:** Core scripting language
- **FFmpeg:** Video compression engine (auto-downloaded)
- **ANSI Escape Codes:** Terminal UI rendering
- **.NET APIs:** File operations, HTTP downloads, ZIP extraction

---

## Architecture

### Script Structure

```
compress_video.ps1
├── Header & Documentation (Lines 1-25)
├── Helper Functions (Lines 27-240)
│   ├── Test-FFmpegAvailability
│   ├── Test-VideoFile
│   ├── Confirm-Overwrite
│   ├── Format-FileSize
│   └── Get-VideoFilesInFolder
├── UI Functions (Lines 242-413)
│   ├── Show-CompressionMenu
│   ├── Get-CompressionParameters
│   └── Show-FileSelectionMenu (with search)
├── Installation Functions (Lines 415-618)
│   ├── Show-FFmpegInstallMenu
│   ├── Show-ManualInstallInstructions
│   └── Install-FFmpeg
├── Processing Functions (Lines 620-680)
│   ├── Show-LoadingIndicator
│   └── Start-VideoCompression
└── Main Script Flow (Lines 682-end)
```

### Key Variables

```powershell
# Global Scope (Main Script)
$ffmpegPath        # Path to ffmpeg.exe
$videoFiles        # Array of detected video files
$fileInfo          # Selected file info object
$inputFile         # Full path to input video
$outputFile        # Full path to output video
$params            # Compression parameters (hashtable)

# Function Scope (Show-FileSelectionMenu)
$searchTerm        # Current search query
$filteredFiles     # Filtered file list
$selectedIndex     # Currently selected item index
```

### Function Dependencies

```
Main Script
  ↓
Test-FFmpegAvailability
  ↓ (if not found)
Show-FFmpegInstallMenu → Install-FFmpeg
  ↓
Get-VideoFilesInFolder
  ↓ (if multiple files)
Show-FileSelectionMenu
  ↓
Show-CompressionMenu → Get-CompressionParameters
  ↓
Start-VideoCompression → Show-LoadingIndicator
```

---

## PowerShell Conventions

### ANSI Escape Codes

```powershell
# Screen Control
"`e[2J`e[H"         # Clear screen and move to home
"`e[H"              # Move cursor to home (0,0)
"`e[0J"             # Clear from cursor to end
"`e[K"              # Clear current line

# Cursor Control
"`e[?25l"           # Hide cursor
"`e[?25h"           # Show cursor

# Colors (use Write-Host -ForegroundColor instead when possible)
-ForegroundColor Cyan      # Primary UI elements
-ForegroundColor Green     # Success messages
-ForegroundColor Red       # Errors
-ForegroundColor Yellow    # Warnings/prompts
-ForegroundColor Gray      # Secondary info
-ForegroundColor White     # Highlighted text
```

### Error Handling Pattern

```powershell
try {
    # Operation that might fail
    $result = Some-Operation
    
    if ($result) {
        Write-Host "✓ Success message" -ForegroundColor Green
    } else {
        Write-Host "✗ Failed message" -ForegroundColor Red
    }
}
catch {
    Write-Host "✗ Error: $($_.Exception.Message)" -ForegroundColor Red
    return $null  # or exit 1
}
finally {
    # Cleanup operations
}
```

### Progress Indication

```powershell
# Spinner animation
$spinners = @('⠋', '⠙', '⠹', '⠸', '⠼', '⠴', '⠦', '⠧', '⠇', '⠏')
while ($condition) {
    $spinner = $spinners[$i % $spinners.Length]
    Write-Host "`r$spinner Loading..." -NoNewline -ForegroundColor Yellow
    $i++
}
```

---

## Common Development Tasks

### Adding a New Compression Preset

**Location:** `Get-CompressionParameters` function (Line ~100)

```powershell
# Add new switch case
4 {  # Ultra High Quality
    return @{
        CRF = 18
        Preset = "slow"
        AudioBitrate = "256k"
        QualityName = "Ultra High Quality"
    }
}
```

**Also update:** `Show-CompressionMenu` to display the new option

### Adding Supported Video Format

**Location:** `Get-VideoFilesInFolder` function (Line ~230)

```powershell
$supportedExtensions = @('.mp4', '.mkv', '.avi', '.mov', '.webm', '.flv')  # Add .flv
```

**Also update:** `Test-VideoFile` function with same list

### Modifying UI Colors

**Color Scheme:**
```powershell
# Primary elements
-ForegroundColor Cyan      # Boxes, borders, headers

# Status indicators
-ForegroundColor Green     # Success (✓)
-ForegroundColor Red       # Errors (✗)
-ForegroundColor Yellow    # Warnings (⚠), prompts

# Content
-ForegroundColor White     # Primary text
-ForegroundColor Gray      # Secondary text
-ForegroundColor DarkGray  # Subtle hints
```

### Adding FFmpeg Parameter

**Location:** `Start-VideoCompression` function (Line ~620)

```powershell
$ffmpegArgs = @(
    "-i", "`"$InputFile`""
    "-vcodec", "libx264"
    "-crf", $Parameters.CRF
    "-preset", $Parameters.Preset
    "-acodec", "aac"
    "-b:a", $Parameters.AudioBitrate
    "-new-parameter", "value"  # Add here
    "-y"
    "`"$OutputFile`""
)
```

---

## FFmpeg Integration

### Detection Logic

```powershell
# Order of detection:
1. Check system PATH → Get-Command ffmpeg
2. Check script directory → Test-Path ./ffmpeg.exe
3. If not found → Trigger installation menu
```

### Auto-Download Implementation

**Source:** https://github.com/BtbN/FFmpeg-Builds/releases  
**File:** `ffmpeg-master-latest-win64-gpl.zip` (~130 MB)  

**Process:**
1. Download ZIP to temp folder
2. Extract to temp folder
3. Find `ffmpeg.exe` recursively (nested in folders)
4. Copy to script directory
5. Cleanup temp files
6. Verify with `ffmpeg -version`

**Key Functions:**
- `Install-FFmpeg` - Main download/extract/install logic
- `Show-FFmpegInstallMenu` - User choice interface

### FFmpeg Command Construction

```powershell
# Template
ffmpeg -i <input> -vcodec libx264 -crf <crf> -preset <preset> -acodec aac -b:a <bitrate> -y <output>

# CRF Values (0-51, lower = better quality)
18-23: Very high quality
23-28: High to medium quality
28-32: Medium to low quality
32+:   Low quality
```

---

## Testing Checklist

### FFmpeg Detection
- [ ] FFmpeg in PATH → Detected correctly
- [ ] FFmpeg in script folder → Detected correctly
- [ ] No FFmpeg → Installation menu appears
- [ ] Auto-download → Completes successfully
- [ ] Manual instructions → Display correctly
- [ ] Offline mode → Shows proper error

### File Scanning
- [ ] 0 video files → Error message shown
- [ ] 1 video file → Auto-select with confirmation
- [ ] Multiple files → Interactive menu appears
- [ ] Mixed file types → Only videos shown
- [ ] Long filenames → Display properly

### Search/Filter
- [ ] Type characters → Filters instantly
- [ ] Case insensitive → "TUT" matches "tutorial"
- [ ] No matches → Helpful message shown
- [ ] Backspace → Removes last character
- [ ] ESC with search → Clears search first
- [ ] ESC empty → Exits

### Arrow Navigation
- [ ] Up arrow → Moves selection up
- [ ] Down arrow → Moves selection down
- [ ] At top → Stays at top
- [ ] At bottom → Stays at bottom
- [ ] Enter → Selects current item
- [ ] Screen refresh → No flicker

### Compression
- [ ] High preset → CRF 23, medium, 192k
- [ ] Medium preset → CRF 28, medium, 128k
- [ ] Low preset → CRF 32, fast, 96k
- [ ] Custom preset → User values accepted
- [ ] Progress indicator → Animates during compression
- [ ] Success → Statistics displayed
- [ ] Failure → Error message shown

### Edge Cases
- [ ] File already compressed → Overwrite prompt
- [ ] Very large file (>1GB) → Handles correctly
- [ ] File with spaces → Processes correctly
- [ ] Unicode filename → Handles correctly
- [ ] Disk full → Error handled
- [ ] FFmpeg crash → Error captured

---

## UI/UX Guidelines

### Box-Drawing Characters

```powershell
# Standard boxes
╔═══╗  # Top
║   ║  # Sides
╚═══╝  # Bottom

# Usage
Write-Host "╔═══════════════════╗" -ForegroundColor Cyan
Write-Host "║   Centered Text   ║" -ForegroundColor Cyan
Write-Host "╚═══════════════════╝" -ForegroundColor Cyan
```

### Status Symbols

```powershell
✓  # Success (U+2713)
✗  # Error (U+2717)
⚠  # Warning (U+26A0)
→  # Selection arrow (U+2192)
⏳ # Loading/waiting (U+23F3)
█  # Cursor/block (U+2588)
```

### Message Format

```powershell
# Success
Write-Host "  ✓ Operation completed successfully!" -ForegroundColor Green

# Error
Write-Host "  ✗ Operation failed: $errorMessage" -ForegroundColor Red

# Warning
Write-Host "  ⚠ Warning: $warningMessage" -ForegroundColor Yellow

# Info
Write-Host "  • Information message" -ForegroundColor Gray
```

### Loading States

```powershell
# Spinner (for processes without progress)
⠋ ⠙ ⠹ ⠸ ⠼ ⠴ ⠦ ⠧ ⠇ ⠏

# Text loading
"⏳ Downloading... Please wait"
"⏳ Processing... 45%"
```

---

## Known Issues & Limitations

### Requirements
- **PowerShell 5.1+** - Script uses modern PowerShell features
- **Windows 10+** - ANSI escape codes require Windows 10 or later
- **.NET 4.5+** - For ZIP extraction functionality
- **Internet connection** - Required for first-time FFmpeg download (one-time only)

### Limitations
- **File size:** No theoretical limit, but large files (>10GB) may be slow
- **Formats:** Only common video formats supported (mp4, mkv, avi, mov, webm)
- **Platform:** Windows-only (FFmpeg download URL is Windows-specific)
- **Concurrent:** Cannot compress multiple videos simultaneously

### Known Bugs
- None currently reported

### Performance Notes
- Search/filter with 1000+ files may be slow
- First FFmpeg download requires ~130 MB and 1-3 minutes
- Large video compression depends on file size and preset

---

## Future Enhancements

### Planned Features
- [ ] Batch compression (multiple files at once)
- [ ] User-defined preset saving/loading
- [ ] Video preview before compression
- [ ] Advanced FFmpeg options (resolution, fps, etc.)
- [ ] Configuration file support
- [ ] Compression queue management
- [ ] Before/after video comparison

### Possible Improvements
- [ ] GUI version (Windows Forms or WPF)
- [ ] Linux/macOS support
- [ ] Hardware acceleration (NVIDIA NVENC, AMD VCE)
- [ ] Resume interrupted compression
- [ ] Compression history log
- [ ] Estimated time remaining

---

## Contributing

### Testing Changes

**Before committing:**
1. Test all compression presets
2. Test with 0, 1, and multiple video files
3. Test search/filter functionality
4. Test FFmpeg auto-download (delete ffmpeg.exe first)
5. Test error scenarios (no internet, disk full, etc.)
6. Verify no PowerShell errors in console

**Manual test script:**
```powershell
# Clean test
Remove-Item ffmpeg.exe -ErrorAction SilentlyContinue
.\compress_video.ps1

# Test with various files
New-Item test_video.mp4  # Create dummy file
.\compress_video.ps1
```

### Code Style

**Function naming:** Verb-Noun (PowerShell convention)
```powershell
Get-VideoFiles      # Good
Show-Menu          # Good
VideoGetter        # Bad
DisplayUI          # Bad
```

**Variable naming:** camelCase for local, PascalCase for parameters
```powershell
$localVariable = "value"
$selectedIndex = 0

param (
    [string]$FilePath,
    [int]$MaxCount
)
```

**Comments:** Only for complex logic, not obvious code
```powershell
# Good: Explain WHY
# Extract nested ffmpeg.exe from downloaded archive structure

# Bad: Explain WHAT (obvious from code)
# Loop through files
```

### Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add batch compression support
fix: resolve search filter case sensitivity
docs: update AGENTS.md with new examples
refactor: simplify FFmpeg detection logic
perf: optimize file scanning for large directories
```

### Pull Request Guidelines

1. **One feature per PR** - Keep PRs focused
2. **Test thoroughly** - Include test results in PR description
3. **Update documentation** - Update AGENTS.md if architecture changes
4. **No breaking changes** - Maintain backward compatibility
5. **Version bump** - Update version number in header comments

---

## Quick Reference

### File Operations
```powershell
Get-ChildItem -Path $folder -Filter "*.mp4"
Test-Path $filePath
Get-Item $filePath | Select-Object Name, Length
Join-Path -Path $folder -ChildPath $filename
```

### String Operations
```powershell
$string -like "*pattern*"          # Wildcard match
$string -match "regex"             # Regex match
$string.Substring(0, 5)            # First 5 chars
$string.Length                     # String length
```

### Array Operations
```powershell
$array.Count                       # Length
$array[0]                          # First item
$array | Where-Object { $_ }       # Filter
$array | Sort-Object Name          # Sort
```

### Hash Tables (Parameters)
```powershell
$params = @{
    Key1 = "Value1"
    Key2 = 123
}
$params.Key1                       # Access
$params['Key2']                    # Access (alternative)
```

---

## Support

**Author:** Faiz Intifada  
**Version:** 1.0  
**License:** MIT (implied)  

**For issues or questions:**
- Check this AGENTS.md first
- Review the script comments
- Test in isolated environment
- Document reproduction steps

---

*This documentation is designed for AI coding agents (Droid, Claude, Cursor, etc.) to understand and work with the FastCompress codebase effectively.*
