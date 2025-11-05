# Contributing to FastCompress

First off, thank you for considering contributing to FastCompress! 🎉

It's people like you that make FastCompress such a great tool.

## Code of Conduct

This project and everyone participating in it is governed by a simple principle: **Be respectful and constructive**.

## How Can I Contribute?

### Reporting Bugs 🐛

Before creating bug reports, please check the existing issues to avoid duplicates.

**When reporting bugs, include:**
- Operating System and version
- Script version (PowerShell/Bash/CMD)
- FFmpeg version (`ffmpeg -version`)
- Steps to reproduce
- Expected vs actual behavior
- Error messages (if any)
- Video file details (size, format, codec)

**Template:**
```markdown
**Environment:**
- OS: Windows 11 / macOS 13.2 / etc.
- Script: compress_video.ps1 / .sh / .bat
- FFmpeg: version x.x.x

**Description:**
Clear description of the bug

**Steps to Reproduce:**
1. Step one
2. Step two
3. ...

**Expected Behavior:**
What should happen

**Actual Behavior:**
What actually happened

**Screenshots/Logs:**
If applicable
```

### Suggesting Features 💡

Feature requests are welcome! Please provide:
- Clear description of the feature
- Why it would be useful
- Example use cases
- Any implementation ideas

### Pull Requests 🔧

**Process:**
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Test thoroughly
5. Commit with conventional commits
6. Push to your fork
7. Open a Pull Request

**Requirements:**
- One feature per PR
- Follow existing code style
- Test on target platform(s)
- Update documentation if needed
- No breaking changes without discussion

## Development Guidelines

### Code Style

#### PowerShell
```powershell
# Use approved verbs
function Get-VideoFiles { }  # Good
function VideoGetter { }      # Bad

# Use PascalCase for functions and parameters
function Show-CompressionMenu {
    param (
        [string]$FilePath,
        [int]$Quality
    )
}

# Use camelCase for local variables
$videoFiles = Get-ChildItem
$selectedIndex = 0

# Comments for complex logic only
# Extract nested ffmpeg.exe from archive structure
$ffmpegExe = Get-ChildItem -Filter "ffmpeg.exe" -Recurse
```

#### Bash
```bash
# Use lowercase with underscores
function check_ffmpeg() { }

# Use clear variable names
video_files=()
selected_index=0

# Comments for complex logic
# Find ffmpeg binary in nested directory structure
ffmpeg_bin=$(find /tmp/extract -name "ffmpeg" -type f)
```

#### Batch
```batch
REM Use labels for functions
:check_ffmpeg

REM Use UPPERCASE for environment variables
SET "FFMPEG_PATH=C:\path"
SET "VIDEO_COUNT=0"

REM Clear comments
REM Check if ffmpeg is in system PATH
```

### Testing Checklist

Before submitting a PR, test:

**All Platforms:**
- [ ] FFmpeg detection (present/absent)
- [ ] Auto-download workflow
- [ ] File scanning (0, 1, many files)
- [ ] All compression presets
- [ ] Output file naming
- [ ] Overwrite protection
- [ ] Error scenarios

**PowerShell Specific:**
- [ ] Arrow key navigation
- [ ] Real-time search/filter
- [ ] ANSI color rendering

**Bash Specific:**
- [ ] Homebrew installation
- [ ] Direct download
- [ ] File permissions
- [ ] macOS compatibility

**CMD Specific:**
- [ ] Basic color support
- [ ] PowerShell download invocation
- [ ] Windows 7+ compatibility

### Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `perf`: Performance improvements
- `test`: Adding/updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(powershell): add batch compression support

Allows users to select multiple videos and compress them sequentially.
Includes progress tracking for batch operations.

Closes #42
```

```
fix(bash): resolve permission error on macOS Catalina

Changed chmod command to handle security restrictions.
Tested on macOS 10.15 through 13.2.

Fixes #38
```

```
docs(readme): add troubleshooting section for Linux

Added common issues and solutions for Linux users attempting
to use the Bash version with modifications.
```

## Project Structure

```
fastcompress/
├── compress_video.ps1      # Windows PowerShell version
├── compress_video.sh       # macOS Bash version
├── compress_video.bat      # Windows CMD version
├── README.md               # User documentation
├── AGENTS.md               # Developer documentation
├── CONTRIBUTING.md         # This file
├── LICENSE                 # MIT License
└── .gitignore             # Git ignore rules
```

## Development Workflow

### Setting Up Development Environment

**Clone the repository:**
```bash
git clone https://github.com/julianromli/fastcompress.git
cd fastcompress
```

**Test locally:**
```bash
# PowerShell
.\compress_video.ps1

# Bash
chmod +x compress_video.sh
./compress_video.sh

# CMD
compress_video.bat
```

### Making Changes

1. **Create a branch:**
```bash
git checkout -b feature/your-feature-name
```

2. **Make changes:**
- Edit relevant script(s)
- Update documentation
- Add comments for complex logic

3. **Test thoroughly:**
- Test on target platform(s)
- Test edge cases
- Verify error handling

4. **Commit changes:**
```bash
git add .
git commit -m "feat: your feature description"
```

5. **Push to your fork:**
```bash
git push origin feature/your-feature-name
```

6. **Open Pull Request:**
- Describe changes clearly
- Reference related issues
- Include test results

## Areas for Contribution

### High Priority

- [ ] Batch compression support (multiple files)
- [ ] Progress bar for downloads
- [ ] Resume interrupted compression
- [ ] Configuration file support
- [ ] Hardware acceleration (NVENC, QuickSync)
- [ ] Linux support (Bash version adaptation)

### Medium Priority

- [ ] GUI version (Electron/WPF/Tkinter)
- [ ] Video preview before compression
- [ ] Compression history log
- [ ] Custom output naming patterns
- [ ] Subtitle stream handling
- [ ] Audio-only compression mode

### Low Priority

- [ ] Translations (i18n)
- [ ] Compression profiles (save/load presets)
- [ ] Before/after video comparison
- [ ] Estimated time remaining
- [ ] Email notification on completion
- [ ] Cloud storage integration

### Documentation

- [ ] Video tutorials
- [ ] Usage examples
- [ ] FAQs
- [ ] Performance benchmarks
- [ ] Best practices guide

## Questions?

If you have questions:
1. Check [AGENTS.md](AGENTS.md) for technical details
2. Read [README.md](README.md) for usage information
3. Search existing issues
4. Open a new issue with [Question] tag

## Recognition

Contributors will be:
- Listed in README.md acknowledgments
- Credited in release notes
- Given a shout-out on social media (if desired)

Thank you for making FastCompress better! 🚀
