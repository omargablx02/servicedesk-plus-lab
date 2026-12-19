# T39 - Laptop stuck in restart loop after Windows update

- Priority: Medium

## Requester description

Laptop restarts repeatedly after the latest Windows update and cannot reach the desktop. Sales files unreachable.

## What was checked

Booted into WinRE and uninstalled the latest cumulative update. Ran SFC and DISM with no errors, then paused updates for 7 days and confirmed with the user that files were accessible.

## Root cause

Faulty cumulative update.

## Fix

Uninstalled the latest cumulative update in WinRE, ran SFC and DISM (no errors), paused updates for 7 days, and confirmed file access with the user.

## Closure

Closed with first-contact resolution (FCR) (status shown in screenshot).

## Screenshot

- Ticket screenshot: [../../evidence/04-t39-laptop-restart-loop.png](../../evidence/04-t39-laptop-restart-loop.png)
