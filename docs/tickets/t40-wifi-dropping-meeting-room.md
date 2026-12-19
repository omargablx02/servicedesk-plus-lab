# T40 - Wi-Fi dropping in Meeting Room 2

- Priority: Medium

## Requester description

Wi-Fi disconnects every few minutes in Meeting Room 2. Users on video calls get dropped.

## What was checked

Checked the access point serving Meeting Room 2 and found its 5GHz channel overlapped with the neighbouring access point. Moved it to a non-overlapping channel and updated the firmware. Ran a 20 minute ping test with 0% loss and confirmed with the user.

## Root cause

Channel overlap on the access point.

## Fix

Moved the access point to a non-overlapping 5GHz channel, updated firmware, ran a 20 minute ping test (0% loss), and confirmed with the user.

## Closure

Closed with first-contact resolution (FCR) (status shown in screenshot).

## Screenshot

- Ticket screenshot: [../../evidence/05-t40-wifi-dropping-meeting-room.png](../../evidence/05-t40-wifi-dropping-meeting-room.png)
