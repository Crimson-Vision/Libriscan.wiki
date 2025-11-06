
## 1. Can APL's Omeka Instance Accept File Uploads for Metadata?

###  Yes, with multiple methods

Omeka S supports several methods for metadata upload:

#### A. CSV Import Module (Primary Method)
- Native CSV import functionality via CSV Import module
- Supports batch upload of items with metadata
- Can map CSV columns to Dublin Core and other vocabulary properties
- Automap feature for columns named with vocabulary terms (e.g., "dcterms:title")
- Supports multivalue fields with custom delimiters
- Can link to external file URLs for automatic file download and attachment

#### B. API Upload
- REST API available for programmatic item creation
- JSON format for metadata
- File uploads can be attached via /api/media endpoint
- Requires API key authentication

#### C. Manual Upload via UI
- Individual item creation through admin interface
- Direct file upload with metadata entry
- Supports Dublin Core and custom vocabularies

## 2. Does Dublin Core XML Schema Work, or Is a Different Format Needed?

### Multiple formats supported, but CSV and JSON are preferred

#### Supported Import Formats:

**CSV (Recommended)**
- Most widely used and supported
- Easy to create from spreadsheets
- Built-in module support
- Column headers map to vocabulary terms
- Example: "dcterms:title", "dcterms:description", "dcterms:creator"

**JSON (API)**
- Used for REST API interactions
- Programmatic imports
- Structured data representation

**XML/RDF (Limited)**
- Dublin Core RDF/XML supported for export via OAI-PMH
- Direct XML import requires custom development or third-party modules
- Not a native import format for bulk operations

**OAI-PMH Harvesting**
- Can harvest from other repositories
- Supports oai_dc (Dublin Core) format
- Metadata crosswalking available

#### Dublin Core Support:
- Dublin Core Terms (dcterms) is the default vocabulary in Omeka S
- All 15 Dublin Core elements fully supported
- Dublin Core Type vocabulary included
- Can extend with Dublin Core Extended plugin/module

## 3. Does Omeka Extract Data from Uploaded Object's Internal Metadata?

### Yes, with modules - not automatic by default

#### Extract Metadata Module (Omeka S)
Provides automatic extraction of embedded metadata from files:

**Supported Extractors:**
- ExifTool: Wide format support (images, audio, video, documents)
- Exif: JPEG and TIFF EXIF data
- getID3: Audio and video metadata
- Tika: Document metadata (requires Java)
- OHMS: Oral history metadata

**Extractable Metadata Types:**
- EXIF (camera settings, dates, location)
- IPTC (keywords, captions, headlines)
- XMP (Adobe metadata standard)
- PDF properties
- Audio/video technical metadata

**Workflow:**
1. Install Extract Metadata module
2. Configure extractors and enable desired ones
3. Define JSON Pointer mappings to Dublin Core fields
4. Automatic extraction on upload, or batch extraction for existing files

**Example Mapping:**
```
Resource: Media
Extractor: Exif
Pointer: /EXIF/DateTimeOriginal
Property: Dublin Core : Date Created
```

#### Bulk Import Files Module
- Specialized module for bulk file import with metadata
- Direct mapping from internal metadata to Dublin Core
- Supports EXIF, IPTC, XMP extraction
- Configuration files define metadata crosswalks

#### Default Behavior:
- **Omeka does NOT automatically extract internal metadata by default**
- Requires Extract Metadata module or similar
- Manual configuration of metadata mappings required
- Can be automated once configured


## Technical Considerations

### File Size Limits:
- Web upload: typically 2-128 MB depending on configuration
- FTP/Dropbox plugin: larger files supported
- CSV import can reference external URLs for files

### Supported File Types:
- Images: JPEG, PNG, TIFF, GIF, WebP
- Documents: PDF, DOCX, TXT
- Audio: MP3, WAV, OGG, M4A
- Video: MP4, MOV, AVI, WebM

### Metadata Extraction Accuracy:
- Dependent on metadata embedded in source files
- JPEG/TIFF: High reliability for EXIF/IPTC
- PDF: Variable, depends on creation method
- Requires manual review and cleanup

## References

- Omeka S User Manual: https://omeka.org/s/docs/user-manual/
- CSV Import Module: https://omeka.org/s/docs/user-manual/modules/csvimport/
- Extract Metadata Module: https://omeka.org/s/docs/user-manual/modules/extractmetadata/
- Omeka S API Documentation: https://omeka.org/s/docs/developer/api/
- Dublin Core Metadata Initiative: https://www.dublincore.org/