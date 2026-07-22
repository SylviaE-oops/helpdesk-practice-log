# Ticket: VPN Connection Failure

**Date:** 2026-07-24
**Category:** Network
**Priority:** High
**Tools used:** VPN client logs (simulated), Network diagnostics

## Symptom reported by user

*Placeholder — replace with your actual scenario.*
"I can't connect to the VPN from home. It just times out. I need access to shared drives for a deadline today."

## Initial triage

- Confirmed user's internet connection was working outside the VPN
- Asked whether this had worked before and what changed recently (new router, OS update, etc.)
- Flagged as high priority due to deadline impact

## Troubleshooting steps taken

1. Reviewed VPN client logs for error codes
2. Verified user credentials weren't the issue (recent password reset had already synced)
3. Checked for known outages or maintenance windows
4. Had user restart VPN client and reboot machine
5. Confirmed correct VPN server/gateway was selected in client settings

## Root cause

Client was pointed at a deprecated VPN gateway address after a recent infrastructure change that hadn't propagated to the user's saved client profile.

## Resolution

Updated the VPN client configuration to point to the current gateway; confirmed successful connection and shared drive access.

## Time to resolve

~15 minutes

## What I'd do differently / lesson learned

Given the deadline pressure, I'd document and escalate proactively if I couldn't confirm the root cause within a few minutes — high priority tickets need a clear path to escalation, not just persistence.

## Skills demonstrated

Network Troubleshooting, VPN Configuration, Prioritization Under Pressure, Escalation Judgment
