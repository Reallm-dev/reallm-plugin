---
name: reallm-release-check
description: Get an app that uses Reallm ready for TestFlight and the App Store - switch its Reallm app to App Attest's production environment, keep Xcode and TestFlight builds working side by side, and confirm a real iPhone gets a reply. Use it whenever someone is about to archive, upload to TestFlight, invite testers or submit to the App Store an app that uses Reallm, or a TestFlight build fails with invalid_attestation while Xcode builds work.
metadata:
  author: Reallm
  homepage: https://docs.reallm.dev
---

# Release check for an app that uses Reallm

Builds run from Xcode attest in Apple's **development** App Attest environment. TestFlight and App Store builds always attest in **production**. Reallm checks one environment per app, so an app record still on `development` refuses every TestFlight build with `invalid_attestation`, and a Simulator reply proves nothing about it (the Simulator uses a developer token and skips App Attest).

## 1. Find where things stand

1. `list_apps` for the project: the app's bundle id and its `app_attest_environment`.
2. Read the app target's bundle ids per build configuration (`PRODUCT_BUNDLE_IDENTIFIER` in `project.pbxproj` or its `.xcconfig` files). Note whether Debug and Release share one.
3. If the target has an App Attest entitlement (`com.apple.developer.devicecheck.appattest-environment`), note its value. It only affects development-signed builds; TestFlight and the App Store ignore it.

## 2. Choose, with the developer

Ask one question if the answer isn't obvious from the project: **do they still need to run builds from Xcode on a device against Reallm after this release?**

- **No, or rarely:** switch the app to `production` with `save_app` (its `id` and `app_attest_environment`). Xcode builds on a device will then be refused until it's switched back; the Simulator keeps working with its developer token.
- **Yes (the usual case for an app still in development):** give the development build its own bundle id (for example `com.example.app.dev` in the Debug configuration), and its own Reallm app in `development` with its own app key, then switch the main app to `production`. Pick the app key per configuration (an `.xcconfig` value read through `Info.plist`, or `#if DEBUG`). Don't flip one shared app back and forth: whichever build isn't current fails.

Say what each choice means in one line each, recommend one, and let them pick. Then make the changes.

## 3. Prove it on a real device

1. The developer uploads the build, deletes any Xcode build of the app from a physical iPhone, gets the new one from TestFlight, and sends one message. This step is theirs; hand it over as [references/developer-handoffs.md](references/developer-handoffs.md) words it, with the screen to open.
2. `list_requests` with the app's `app_id`, `source: "device"` and `outcome: "ok"`. The newest row has to be newer than the switch. `get_setup_status` won't tell you anything new here: `first_request` was already true from the Simulator.
3. A `developer_token` row doesn't count. If there's no new `device` row, use the reallm-debug-requests skill: `invalid_attestation` means the environment, bundle id or team id doesn't match the signed build.

## 4. The rest of the checklist

- No provider key anywhere in the app, its plists, xcconfig files or schemes. Search once more.
- The developer token lives only in a scheme that isn't shared, and the SDK only reads it in debug builds where App Attest can't run, so nothing to remove for release.
- The app key in the release build is the one for the `production` app.
- `Reallm.configure` has no `baseURL`, or one that points at Reallm's real server: never `localhost`, `127.0.0.1` or a development machine, which a phone can't reach.
- If the app uses `ReallmApple` with Private Cloud Compute, the release build is signed with Apple's Private Cloud Compute entitlement.
- The project allows only the models it uses: `save_project` with `model_access: "allowed_only"` and `allow_models` for any plain model id the app calls (aliases skip the list). Ask first; it refuses any other model.
- Allowances have their real amounts, not test ones (`list_allowances`), and Prompts the app calls are published (`list_prompts`).
- The developer's Reallm plan covers the expected traffic (`whoami`); on Free and Indie chat pauses at the month's number.

Tell the developer what you changed, which app key each configuration uses, and the result of the device check.
