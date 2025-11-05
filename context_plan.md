## context_plan.md

```markdown
# Video Compression PowerShell Script - Context Plan

## Project Overview
PowerShell script untuk compress video secara interaktif dengan ffmpeg. Script harus portable, user-friendly, dan support multiple compression presets.

## Requirements
### Functional Requirements
1. **Interactive Input**: Script meminta input nama file dan extension (e.g., video_a.mp4)
2. **Compression Options**: Menampilkan menu pilihan compression type:
   - High Quality (CRF 23, bitrate lebih tinggi)
   - Medium Quality (CRF 28, balanced)
   - Low Quality (CRF 32, file size kecil)
   - Custom (user input manual parameters)
3. **Output Naming**: Hasil compression otomatis dengan suffix `_compressed` sebelum extension
4. **Error Handling**: Validasi file exists, ffmpeg installed, dan format supported

### Technical Requirements
- **Dependencies**: FFmpeg (harus sudah installed dan ada di PATH atau local folder)
- **Supported Formats**: .mp4, .mkv, .avi, .mov, .webm
- **PowerShell Version**: Compatible dengan PowerShell 5.1+ dan PowerShell 7+
- **Codec**: Menggunakan libx264 untuk video dan AAC untuk audio

### Non-Functional Requirements
- Script harus portable (bisa di-copy ke folder manapun)
- Menampilkan progress bar atau status saat compress
- Logging output ffmpeg untuk debugging
- Cleanup pada error

## File Structure
```

/video_folder/
├── compress_video.ps1        \# Main script
├── video_a.mp4               \# Source video
└── video_a_compressed.mp4    \# Output (after execution)

```

## Script Flow
1. Tampilkan welcome message
2. Prompt user untuk input filename dengan extension
3. Validasi file exists dan format supported
4. Check ffmpeg availability
5. Tampilkan menu compression options:
```

    High Quality (CRF 23, ~80% original size)[^1]
    Medium Quality (CRF 28, ~60% original size)[^5]
    Low Quality (CRF 32, ~40% original size)[^2]
    Custom Settings[^6]
    ```
6. User memilih option
7. Confirm dengan user sebelum execute
8. Execute ffmpeg dengan parameters sesuai pilihan
9. Monitor progress dan tampilkan status
10. Selesai → output final filename

## FFmpeg Command Templates
### High Quality
```

ffmpeg -i \$inputFile -vcodec libx264 -crf 23 -preset medium -acodec aac -b:a 192k \$outputFile

```

### Medium Quality
```

ffmpeg -i \$inputFile -vcodec libx264 -crf 28 -preset medium -acodec aac -b:a 128k \$outputFile

```

### Low Quality
```

ffmpeg -i \$inputFile -vcodec libx264 -crf 32 -preset fast -acodec aac -b:a 96k \$outputFile

```

## Error Handling Cases
- File not found → Display error dan exit
- FFmpeg not installed → Display instruction untuk install
- Unsupported format → List supported formats
- Output file already exists → Ask untuk overwrite atau rename
- Compression failed → Display ffmpeg error log

## Success Criteria
- Script berjalan tanpa error pada test cases
- Output file memiliki naming convention yang benar
- Compression berhasil dengan quality sesuai preset
- User experience smooth dan informative

## Testing Checklist
- [ ] Input valid filename → Compress berhasil
- [ ] Input invalid filename → Error message clear
- [ ] FFmpeg not in PATH → Error handling proper
- [ ] Output file exists → Overwrite confirmation
- [ ] All compression presets working correctly
- [ ] Progress indication visible
- [ ] Final output naming correct
```


***

## Prompt untuk Droid CLI

```
Create an interactive PowerShell script named `compress_video.ps1` for video compression with the following requirements:

SCRIPT BEHAVIOR:
1. Interactive mode: Prompt user to input video filename with extension (e.g., "video_a.mp4")
2. Validate file exists and format is supported (.mp4, .mkv, .avi, .mov, .webm)
3. Check if ffmpeg is available in PATH or current directory
4. Display compression options menu:
   - Option 1: High Quality (CRF 23, ~80% original size)
   - Option 2: Medium Quality (CRF 28, ~60% original size)
   - Option 3: Low Quality (CRF 32, ~40% original size)
   - Option 4: Custom (allow manual CRF and preset input)
5. Show confirmation before processing
6. Execute ffmpeg compression with selected preset
7. Output filename format: `<original_name>_compressed.<extension>`
   Example: video_a.mp4 → video_a_compressed.mp4

TECHNICAL SPECS:
- Use libx264 codec for video
- Use AAC codec for audio with appropriate bitrates (192k/128k/96k based on quality)
- Include preset parameter: medium for High/Medium, fast for Low
- Display ffmpeg output for progress monitoring
- Handle errors gracefully with clear messages

ERROR HANDLING:
- File not found → Display error and exit
- FFmpeg not available → Show installation instructions
- Unsupported format → List supported formats
- Output file exists → Ask to overwrite or abort
- Compression fails → Display ffmpeg error details

SCRIPT STRUCTURE:
- Clear, readable code with comments
- Functions for validation, menu display, and compression execution
- Use Write-Host for colored output (success = Green, error = Red, info = Yellow)
- Include progress indication during compression

FFMPEG COMMAND TEMPLATES:
High Quality: ffmpeg -i input -vcodec libx264 -crf 23 -preset medium -acodec aac -b:a 192k output
Medium Quality: ffmpeg -i input -vcodec libx264 -crf 28 -preset medium -acodec aac -b:a 128k output
Low Quality: ffmpeg -i input -vcodec libx264 -crf 32 -preset fast -acodec aac -b:a 96k output

Ensure the script is portable and can be dropped into any folder containing videos to work immediately.
```


***