# Ticket: Printer Not Responding

**Date:** 2026-07-23
**Category:** Hardware
**Priority:** Low
**Tools used:** Remote desktop (simulated), Print spooler management

## Symptom reported by user

*Placeholder — replace with your actual scenario.*
"The printer on the 3rd floor isn't printing anything. Jobs just sit in the queue."

## Initial triage

- Asked which printer (name/location) and whether other users on the same printer were affected
- Checked if this was isolated to one machine or shared across the floor

## Troubleshooting steps taken

1. Remoted into the user's machine
2. Checked print queue — several stuck jobs
3. Restarted the print spooler service
4. Cleared the stuck queue
5. Sent a test print to confirm resolution

## Root cause

A corrupted print job had jammed the spooler, blocking all subsequent jobs from processing.

## Resolution

Cleared the print queue and restarted the print spooler service; confirmed with a successful test print.

## Time to resolve

~10 minutes

## What I'd do differently / lesson learned

Could have checked printer status/connectivity first before assuming a queue issue — would build a faster mental checklist for future hardware tickets.

## Skills demonstrated

Remote Desktop, Print Spooler Troubleshooting, Hardware Diagnostics
