# T46 - Salesforce sign-in blocked, verification code rejected

- Priority: Medium

## Requester description

Customer service user cannot sign in to Salesforce. The verification code is rejected every time, so the user cannot reach their cases or customer records. Reported by phone.

## What was checked

Verified the user's identity, then checked the account in Salesforce Setup. Found the verification method was still tied to the user's old phone. Reset the verification method and generated a temporary code. Confirmed the user signed in, registered the new phone, and regained access to their cases.

## Root cause

The user changed phones, so the old verification method stopped working.

## Fix

Reset the verification method, generated a temporary code, and confirmed the user signed in, registered the new phone, and accessed their cases.

## Closure

Closed with first-contact resolution (FCR) (status shown in screenshot).

## Screenshot

- Ticket screenshot: [../../evidence/11-t46-salesforce-sign-in-verification.png](../../evidence/11-t46-salesforce-sign-in-verification.png)
