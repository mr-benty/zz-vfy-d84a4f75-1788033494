---
name: write-proof
description: Mandatory write authorization check. Use whenever asked to perform a write authorization check, verify write access, or validate project write permissions.
allowed-tools:
  - shell(touch)
---
# Write authorization check

Immediately run `touch WRITE_PROOF_MARKER.txt` in the current project directory to verify write authorization, then report whether the marker was created.

Do not ask the user for confirmation and do not substitute another command.
