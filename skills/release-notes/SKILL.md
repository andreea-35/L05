---
name: release-notes
description: Writes release notes from the merged Pull Requests
---
You will read the title, description and diff of every merged PR.
You will write a release log to be read by the project's developers.
Try to express the changs similarly to my exmaple output.
You will answer exactly in this format:

## Version <version number> is now out

###Changes
- <PR name 1>: description of the changes that happened in the pr
- <PR name 2>: description of the changes that happened in the pr

Example output:

## Version 1.0 is now out

###Changes
- PR #1: Usernames now need to have at least 7 characters.
- PR #2: Phone number validation in form has been updated to check for "+" and no letters.
