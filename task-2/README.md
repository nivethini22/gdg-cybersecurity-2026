# Task 2 – Hidden Recipe (Image Steganography)

## Objective
The challenge provided a PNG image file named `heheheha.png`.
The objective was to analyze the image and identify any hidden
data embedded within it.

## Tools Used
- file
- binwalk
- strings
- zsteg

## Methodology
I first verified the file type using the `file` command to confirm
that the image was a valid PNG file. Since CTF challenges often hide
data inside image files, I used `binwalk` to scan for embedded or
compressed data, which indicated the presence of hidden content.

To extract readable information, I used `zsteg`, a steganography
analysis tool. Zsteg revealed readable text hidden within the least
significant bits of the image data. This text formed the second
fragment of the flag.

## Result
The hidden analysis revealed the second part of the flag, which was
saved for final flag construction.

## Conclusion
This task demonstrated how steganography can be used to hide
meaningful information inside image files without altering their
visible appearance.
