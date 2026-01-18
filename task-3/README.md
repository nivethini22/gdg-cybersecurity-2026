# Task 3 – QR Zip Bomb Challenge

## Problem Overview
This challenge involved a zip file containing thousands of QR codes.
Manually scanning each QR code was impractical, so an automated and logical approach was required.

## Initial Observation
After extracting the archive, most QR codes contained decoy messages such as:
- "Nothing useful here"
- "Wrong code"
- "Keep scanning"

This suggested that only one or very few QR codes contained meaningful data.

## Approach Used
Instead of scanning QR codes visually, I decoded all QR images programmatically and stored their outputs in a single text file.

Once all outputs were collected, I searched for anomalies such as:
- Encoded strings
- Unusual symbols
- Base64-like patterns

## Key Discovery
Among thousands of decoded messages, one output stood out because it contained a Base64-encoded string instead of plain English text.

Decoding this Base64 string revealed the hidden flag.

## Conclusion
The challenge emphasized the importance of automation and pattern recognition in cybersecurity.
Rather than brute force scanning, analyzing output data efficiently led directly to the solution.
