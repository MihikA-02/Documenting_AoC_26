# Day 17: Unwrap the Evidence

**Cybersecurity concepts learned:** Digital forensics, Magic bytes, Metadata, File recovery

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material. *My experience* is from my own notes.

## 1. Lab Overview
**Room content.** Digital forensics on a damaged file: identify it, repair it, read its metadata and extract hidden data.

## 2. Learning Objectives
Use file signatures, metadata and embedded data as evidence.

## 3. Concepts and Technical Definitions
**Digital forensics.** Collecting and examining digital evidence in a repeatable way.

**Magic bytes.** Signature bytes that indicate file type, such as `FF D8 FF` for JPEG.

**Hexadecimal.** Base-16 notation; two digits show one byte.

**Metadata.** Information about a file, including dates and possibly GPS position.

**Embedded data.** Content stored inside or after another file.

## 4. Tools and Technologies
**file** identifies types from content. **xxd** shows bytes. **hexedit** edits them. **ExifTool** reads metadata. **strings** prints readable text. **binwalk** finds embedded files by signature.

## 5. Commands and Syntax
```bash
cp evidence.bin working.bin
file working.bin
xxd working.bin | head -2
hexedit working.bin
exiftool -c "%.6f" -GPSPosition working.bin
strings working.bin
binwalk -e working.bin
```
`cp` preserves the original. `head -2` shows two lines. `-c` sets the coordinate format. `-e` extracts recognised content. The filenames are examples.

## 6. Practical Methodology
1. Identify the file.
2. Compare its opening bytes with the expected signature.
3. Repair them on a copy.
4. Read metadata and strings.
5. Extract and examine the hidden archive.

## 7. Important Technical Points
**Extra context** (may go beyond the room).

Hash evidence before and after handling and record every step, which supports chain of custody. Metadata can be edited, so corroborate it. Open extracted files in an isolated environment.

## 8. Findings and Observations
**Room content.** The image had a damaged header, location metadata and an encrypted archive. Its password was readable in the same file.

**My experience.** This was one of my favourite rooms. I enjoyed recovering files and working out the hidden codes.

## 9. Challenges and Troubleshooting
**My experience.** Remembering file types and recognising them by their magic bytes.

**Extra context (common fixes).** Still shown as data: check the edited offset. Extraction fails: check binwalk's listed offsets and required unpackers.

## 10. Key Takeaways
**My takeaway.** File extensions cannot be trusted on their own; file signatures show the actual format.

## 11. Important Keywords
- **Offset:** position within a file.
- **File carving:** recovering files from raw data.
- **Steganography:** hiding information inside other content.

## 12. Further Learning
Disk imaging, Autopsy, memory forensics and timelines.
