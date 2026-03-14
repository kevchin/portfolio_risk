# Image Deduplication and Organization Utilities

A set of Python utilities for deduplicating, organizing, and searching your photo archive.

## Features

### Image Deduplication (`image_dedup.py`)
- **Checksum-based deduplication**: Uses MD5 and SHA256 to find exact duplicates
- **Perceptual hashing**: Finds similar images (resized, slightly edited) using pHash, aHash, and dHash
- **Multi-format support**: HEIC, JPG, JPEG, PNG, HEIF
- **Metadata extraction**: EXIF dates, GPS coordinates, camera info
- **Folder comparison**: Compare new photos against your archive

### Image Organization (`image_organizer.py`)
- **Date-based organization**: Organize into YEAR/MONTH/DAY folder structure
- **Metadata extraction**: Parse EXIF dates, GPS coordinates, camera information
- **SQLite database**: Store and search image metadata
- **Natural language search**: Search by date, captions, camera, location keywords
- **Tag support**: Add custom tags to images for better organization

## Installation

```bash
cd image_utils
pip install -r requirements.txt
```

## Quick Start

### 1. Find Duplicates in a Folder

```bash
python image_dedup.py find-dups --dir /path/to/photos --output report.txt
```

### 2. Compare New Photos Against Archive

```bash
python image_dedup.py compare \
    --archive /path/to/archive \
    --new /path/to/new/photos \
    --output comparison_report.txt
```

### 3. Create an Index of Your Archive

```bash
python image_dedup.py index \
    --dir /path/to/archive \
    --output archive_db.json
```

### 4. Organize Photos by Date

```bash
# Preview what would happen (dry-run)
python image_organizer.py organize \
    --source /path/to/photos \
    --dest /path/to/organized \
    --dry-run

# Actually organize (copy mode)
python image_organizer.py organize \
    --source /path/to/photos \
    --dest /path/to/organized

# Move files instead of copying
python image_organizer.py organize \
    --source /path/to/photos \
    --dest /path/to/organized \
    --move
```

### 5. Create Searchable Database

```bash
python image_organizer.py index \
    --dir /path/to/organized/archive \
    --output photos.db
```

### 6. Search Your Photos

```bash
# Search by date and keywords
python image_organizer.py search \
    --db photos.db \
    --query "beach December 2024"

# Search by camera
python image_organizer.py search \
    --db photos.db \
    --query "Canon"

# View database statistics
python image_organizer.py stats --db photos.db
```

## Workflow Example

Here's a typical workflow for processing new photos:

```bash
# Step 1: Compare new photos against your archive
python image_dedup.py compare \
    --archive ~/Pictures/Archive \
    --new ~/Downloads/NewPhotos \
    --output comparison.txt

# Step 2: Review the report to see what's unique
# (Open comparison.txt and look at "UNIQUE IMAGES" section)

# Step 3: Organize the unique photos into your archive structure
python image_organizer.py organize \
    --source ~/Downloads/NewPhotos \
    --dest ~/Pictures/Archive \
    --save-db photos.db

# Step 4: Search for specific photos later
python image_organizer.py search \
    --db photos.db \
    --query "kids beach 2024"
```

## How It Works

### Deduplication Strategy

1. **Exact Duplicates**: Files with identical SHA256 checksums are exact duplicates
2. **Similar Images**: Perceptual hashes (pHash) detect images that look the same but may have different file sizes or formats

### Organization Strategy

1. **Date Priority**: 
   - First tries EXIF `DateTimeOriginal`
   - Falls back to EXIF `DateTime`
   - Finally uses file modification time

2. **Folder Structure**: `YEAR/MONTH/DAY/` (e.g., `2024/12/25/`)
   - Images without complete dates go to `YEAR/unknown_month/` or `unknown_date/`

3. **Conflict Resolution**: If filename exists, adds checksum prefix to avoid overwriting

### Search Capabilities

The search system supports:
- **Year matching**: "2024" finds images from 2024
- **Month matching**: "December" or "Dec" finds images from December
- **Keyword matching**: Searches captions and camera info
- **Combined queries**: "beach December 2024" finds beach photos from December 2024

## Future Enhancements

Planned features for future development:

1. **Caption Management**: Add/edit captions for images via CLI or GUI
2. **GPS Reverse Geocoding**: Convert coordinates to location names
3. **Face Detection**: Identify and tag people in photos
4. **Web Interface**: Browser-based search and management
5. **Batch Tagging**: Apply tags to multiple images at once
6. **Smart Albums**: Create dynamic albums based on search criteria
7. **Export Reports**: Generate HTML galleries or printed reports

## File Formats Supported

- **HEIC/HEIF**: Apple's efficient image format (requires pillow-heif)
- **JPEG/JPG**: Standard photo format
- **PNG**: Lossless format with transparency support

## Requirements

- Python 3.8+
- Pillow (image processing)
- pillow-heif (HEIC support)
- ImageHash (perceptual hashing)
- python-dateutil (date parsing)

## License

MIT License - Feel free to use and modify for your personal photo management needs.
