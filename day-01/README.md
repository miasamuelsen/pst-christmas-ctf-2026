# Day 1 - Julens feilsending 

**Solved**: 3 December 2026

**Category**: Digital Forensics

My first day as an elf officer started with a suspicious email containing a photograph of a snowy forest. The photograph had accidentally been sent to the wrong elf and was believed to have information intended for a group planning to sabotage Christmas.

## Investigation

When first looking at it, it was quite literally just a picture of some snow covered trees. I initially tried inspecting the image through the browser's developer tools, but I decided pretty quickly to import it to VS Code so I could investigate the actual file. 

I started by checking the file type:

```bash
file skog.png
```
![Initial file analysis](screenshots/file-analysis.png)

So, apparently someone is planning to kidnap Rudolf. And apparently my PNG is actually a JPEG.

Before running the command I had no particular reason to question the .png extension. But looking back, that assumption is quite interesting from a security perspective, especially considering how easily a file can be renamed without changing its actual contents. Imagine how often we make similar assumptions without actually verifying what a file contains. We could potentially be overlooking a malicious attachment, like an executable pretending to be an innocent PDF. 

### Metadadata analysis

Since the initial investigation revealed both EXIF metadata and a suspicious comment, I wanted to see what else was stored within the file.

```bash
exiftool skog.png
```
Multiple fields did catch my attention, like the artist Pen Gwyn. Is that a possible suspect? But most interesting of all was the identifier. Its characters were consistent with hexadecimal encoding, so I decided to check this out first. 

### Decoding the identifier

I used [CyberChef](https://gchq.github.io/CyberChef/)to test whether the Identifier contained encoded text by applying the `From Hex` operation.

![Decoding the identifier](screenshots/cyberchef.png)

Aaand there was the flag! 
`PST{FØR_FROKOST}`

So I think it is safe to assume that Rudolf is getting kidnapped before breakfast. 

![Flag submission](screenshots/flag-submission.png)

![Submission result](screenshots/flag-submission-result.png)

## Tools used

- `file`
- ExifTool
- CyberChef

## Resources
- [File command manual](https://manpages.debian.org/unstable/file/file.1.en.html) (Debian)
- [File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) (OWASP)
- [ExifTool documentation](https://exiftool.org/exiftool_pod.html) (ExifTool)