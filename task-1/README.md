# GDG Cybersecurity – Task 1

## Objective
Extract the first flag fragment from gdg_part1.

## Tools Used
- Linux CLI
- git
- base64
- git log / git diff

## Approach
- Explored repository files
- Inspected git history
- Recovered deleted config file from previous commit
- Extracted FLAG_PART_1

## Result
FLAG PART 1: sw1ss_

## Notes
This task focused on git forensics and commit history analysis.
# GDG Cybersecurity Recruitment 2026 – Task 1

## What was given
A folder named gdg_part1 containing multiple files and a git repository.

## Goal
Find the first part of the flag hidden inside the folder.

## Tools I used
- Linux terminal
- git (log, diff)
- base64 decoder

## What I did
I first explored all the files inside the folder but nothing directly showed the flag.
Since it was a git repository, I checked the commit history using git log.

One of the commits mentioned that a config file was removed because it contained secrets.
I used git diff on the previous commit and found a deleted file called config.txt.

Inside that file, the first part of the flag was clearly written.

## Result
First flag fragment:
sw1ss_

## Learning
This task helped me understand how sensitive information can still be recovered from git history even after files are deleted.
