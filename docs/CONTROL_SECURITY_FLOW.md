# SmartAnPro remote-control security flow

Status: implementation specification; not yet wired to the vehicle cloud.

## User-confirmed requirements

- Vehicle: 2024 third-generation Changan CS75 PLUS, 1.5T.
- The owner's official SmartAn app can display the vehicle and remotely lock/unlock it.
- The official app asks for an additional control security password/PIN for lock/unlock.
- SmartAnPro must not require fingerprint authentication.

## Required interaction

1. User taps Lock or Unlock.
2. App shows a clear vehicle/action confirmation (vehicle nickname/plate masked locally, requested action).
3. App prompts for the control PIN using a password-style field (masked, no clipboard suggestion where supported).
4. PIN is passed only to the verified, legitimate authentication operation for this one request. Never include it in logs, crash reports, analytics, URLs, source code, or chat.
5. App submits the request only after the legitimate account session and PIN checks succeed.
6. App displays "Sending" / "Waiting for vehicle" while pending.
7. App shows success only after a final vehicle-side status confirms the requested state. A cloud HTTP success/accepted response is not enough.
8. On timeout, rejected PIN, expired session, offline vehicle, or ambiguous result, show a specific non-success state. Do not automatically retry a physical command.

## Credential handling

- Do not ask the owner to paste a PIN, SMS code, password, cookie, or token into ChatGPT.
- Do not hardcode secrets in the APK or repository.
- Prefer one-operation in-memory PIN handling and clear the field immediately after the request completes.
- If a verified official flow requires a reusable secret, use Android Keystore-backed encryption, require explicit opt-in, and provide a delete option.
- Never store an SMS verification code as a long-lived credential.

## Implementation gates

### Gate A — read-only account session
- Use only the owner's own official account and ordinary verification process.
- Confirm the returned vehicle identity is the 2024 third-generation CS75 PLUS before rendering live data.
- Compare odometer, fuel/range, tyre pressure, lock/door state, and update timestamp with the official app.
- No control endpoints or PIN handling at this gate.

### Gate B — control capability verification
- Establish from reliable documentation or user-authorized official behavior which control operations are supported for this exact model.
- Verify the legitimate PIN challenge/response and server-side result semantics.
- Do not reverse-engineer around authentication, bypass signatures, or replay captured control requests.

### Gate C — controlled release
- Implement one operation at a time, beginning with lock/unlock.
- Require explicit confirmation and a fresh status check.
- Test with the vehicle safely parked and owner present.
- Keep unsupported actions hidden rather than presenting fake controls.

## Known blocker in current repository

The current workflow writes a temporary `MainActivity.kt` bridge whose `authenticate()` method unconditionally reports success to the UI. This is a mock callback only. It must be removed before any APK is represented as having PIN verification or real remote control.

## Release truthfulness

Until Gates A-C pass on the target vehicle, label the build as a UI/demo or integration-test build. Never label it "real vehicle control ready".
