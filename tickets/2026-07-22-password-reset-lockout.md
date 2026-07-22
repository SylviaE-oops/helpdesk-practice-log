# Ticket: Password Reset – Account Lockout

**Date:** 2026-07-22
**Category:** Account & Access
**Priority:** Medium
**Tools used:** Active Directory Users and Computers (simulated), Ticketing system

## Symptom reported by user

*Placeholder — replace with your actual scenario.*
"I've tried logging in three times and now it says my account is locked. I need to get into my email for a meeting in 10 minutes."

## Initial triage

- Confirmed username and employee ID
- Verified identity per standard verification steps
- Checked whether this was a first-time lockout or recurring issue

## Troubleshooting steps taken

1. Looked up the account in Active Directory
2. Confirmed lockout status and lockout timestamp
3. Checked account for suspicious login attempts before resetting
4. Unlocked the account and issued a temporary password
5. Walked the user through setting a new permanent password

## Root cause

User had recently changed their password on a personal device that was still trying to authenticate with the old cached credentials, triggering repeated failed login attempts.

## Resolution

Unlocked the account, reset the password, and had the user update saved credentials on all devices to prevent recurrence.

## Time to resolve

~8 minutes

## What I'd do differently / lesson learned

Ask up front about recently changed passwords and other devices — would have identified the root cause faster instead of just unlocking and moving on.

## Skills demonstrated

Active Directory, Account Lockout Troubleshooting, Identity Verification, Customer Communication
