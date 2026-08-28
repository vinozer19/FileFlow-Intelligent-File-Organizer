# FileFlow

## Intelligent File Organization Utility

FileFlow is a professional, Python-only command-line utility for organizing messy folders safely and automatically.

## Features

- Select a folder to organize
- Scan files and identify file types
- Automatically categorize files
- Create folders automatically
- Preview changes before moving files
- Dry-run support
- Confirmation before modifying files
- Prevent accidental overwriting
- Generate unique filenames
- Detect duplicate filenames
- Detect duplicate content with SHA-256 hashes
- Display file statistics
- Track total files and storage processed
- Maintain organization history
- Undo the latest organization operation
- Generate activity logs
- Support custom extension/category mappings

## Categories

Documents, Images, Videos, Audio, Archives, Code, Spreadsheets, Presentations, and Other.

## Requirements

Python 3.8 or newer. No external packages are required.

## Run

```bash
python main.py
```

On some Linux/macOS systems:

```bash
python3 main.py
```

## Menu

1. Select Folder
2. Scan Files
3. Preview Organization
4. Organize Files
5. View History
6. Undo Last Operation
7. Settings
8. Exit

## Example

Before:

```text
Downloads/
├── photo.jpg
├── resume.pdf
├── report.xlsx
├── movie.mp4
└── project.py
```

After:

```text
Downloads/
├── Documents/resume.pdf
├── Images/photo.jpg
├── Spreadsheets/report.xlsx
├── Videos/movie.mp4
└── Code/project.py
```

## Safety

FileFlow always shows a preview before organizing files. To execute an operation, type `YES`. Existing files are never intentionally overwritten; unique names such as `report_1.pdf` are generated when needed.

## Logs and History

- Activity log: `logs/fileflow.log`
- History: `fileflow_history.json`

## Custom Categories

Edit `config.json` or use Settings to add file extensions to categories.
