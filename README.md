# Detecting-steganography-with-tools-like-StegExpose-analyzing-file-signatures
# Name : Pavan Kalyan P
# Reg No: 212225240104
## AIM:
To detect hidden data using steganography detection tools like StegExpose and analyze file signatures for authenticity and manipulation.
## Requirements:
- **Operating System:** Linux / Windows
- **Tools:**
    - StegExpose (Java-based tool)
    - Hex Editor (e.g., xxd, HxD)
    - File command (Linux) or TrID (Windows)
- **Sample files:**
    - Suspected stego files (.jpg, .png, .wav)
    - Clean reference files
## ARCHITECTURE DIAGRAM:
```mermaid
flowchart TD
    A[Input File: JPG/PNG/WAV] --> B[File Signature Analysis]
    B --> C{Signature Match?}
    C -- Yes --> D[Pass to StegExpose]
    C -- No --> E[File Tampered / Mismatch]
    D --> F[StegExpose Detection: Suspicious or Clean]
    F --> G[Report Findings]
```

## DESIGN STEPS:
### Step 1:
Install StegExpose or use the JAR version to detect steganography in image files.

### Step 2:
Run StegExpose on a directory of suspected image files using the command:

### Step 3:
Analyze file signatures using tools like file, binwalk, or xxd to check for inconsistencies or embedded content.

## PROGRAM:
**Check file type**
```bash
file suspect.jpg
```
or view magic bytes:
```
xxd suspect.jpg | head
```
**Run StegExpose**
```bash
java -jar StegExpose.jar suspect.jpg
```
## OUTPUT:
List of Images with Steganography Detection Scores and File Signature Details

<img width="1042" height="278" alt="image" src="https://github.com/user-attachments/assets/57973097-6940-47f9-bdad-38b8f038f9de" />

<img width="995" height="266" alt="image" src="https://github.com/user-attachments/assets/03991b50-8689-4cca-b5e1-8e67df451d27" />

<img width="818" height="642" alt="image" src="https://github.com/user-attachments/assets/6bb6eb3d-30c5-4fbc-ba99-fd36f7a43430" />

## RESULT:
Hidden data was successfully detected and file signatures were analyzed for irregularities.
