# Changan cloud integration research

Status: research scaffold only. This document does not claim that SmartAnPro is connected to a vehicle.

## Target vehicle

- 2024 third-generation Changan CS75 PLUS, 1.5T.
- The owner confirms the official SmartAn app can still sign in and display the vehicle.
- Compatibility with the community implementation below is **not verified** for this model/year/trim.

## Evidence and limits

The community project [weda0511/ha-changan](https://github.com/weda0511/ha-changan) documents a China-market Changan cloud integration. Its README explicitly says its real-vehicle validation is for the **2018 CS75 (s301-18)** and asks users to verify other models' vehicle fields and assets. Its documentation describes:

- Gateway: `m.iov.changan.com.cn`
- App identifier used by that integration: `CHANGAN`
- Vehicle detail and data endpoints under `/app2/api/*`
- A cloud command submission followed by polling for the final vehicle-side result
- Reauthentication by SMS when the session expires

These are community reverse-engineering findings, not a published guarantee or supported API contract from Changan. The official Changan developer portal describes the Connect X ecosystem and SDK/API resources, but public materials reviewed so far do not establish that it grants this app remote-vehicle-control access for this CS75 PLUS.

## Integration plan

1. Keep the current SmartAnPro UI separate from the cloud transport layer.
2. Implement a **read-only** authenticated session first, using only the owner's own official account and normal verification flow.
3. Confirm the returned vehicle identity matches the owner's 2024 third-generation CS75 PLUS before displaying any live data.
4. Compare a small set of read-only fields against the official app (odometer, fuel/range, tyre pressures, door/lock state, last-update time).
5. Only after model compatibility and permission are confirmed, evaluate each remote-control capability individually. Never report a command as successful merely because the cloud accepted it; require a confirmed final vehicle-side status.
6. Store credentials/tokens only in Android's secure storage; never log or ask the owner to paste passwords, SMS codes, control PINs, or tokens into chat.

## Not yet implemented / verified

- No live login from SmartAnPro.
- No confirmed vehicle ID or model code for this specific vehicle.
- No confirmed data-field mapping for the 2024 third-generation CS75 PLUS 1.5T.
- No real remote-control command has been tested from SmartAnPro.
- No APK produced from this branch should be described as vehicle-control capable until the above checks pass.


## Control security PIN requirement

The owner confirms that the official app requires an additional security password/PIN for remote lock and unlock. SmartAnPro must therefore:

- Present a secure PIN-entry step only after the user explicitly selects a remote-control action.
- Never request the PIN in chat, store it in source code, print it to logs, or send it to analytics.
- Prefer in-memory handling for a single operation; if the verified official protocol requires persistence, use Android Keystore-backed encrypted storage and provide a clear option to remove it.
- Use only the official account/session and the vehicle's supported verification flow. Do not bypass PIN checks or imitate a successful response.
- Display a distinct pending state and wait for a final vehicle-side result before showing success.

## Current build caveat

The existing build workflow overwrites `MainActivity.kt` with a temporary bridge whose `authenticate()` method unconditionally calls `uiAuthResult(true, ...)`. That is a UI stub, not real PIN verification or cloud authentication. It must not be treated as proof that a control action was authorized or executed. Replace it only after the UI callback contract and the legitimate authentication flow are confirmed.

## Safety boundary

Use the official app and account authorization. Do not bypass authentication, defeat signatures, replay captured control requests, or circumvent vehicle security checks. Remote start and other physical actions require additional safety review and explicit confirmation in the app.


## Additional public-source findings (2026-12-25)

- Changan's official developer portal describes Connect X as an ecosystem for vehicle-side/cloud-side services, scenario orchestration, digital-twin capabilities, SDKs, and APIs. The public overview does **not** establish that a third-party Android app can obtain the same remote lock/unlock privileges as the owner's SmartAn app. See [Changan Developer Platform overview](https://open.sda.changan.com.cn/docCenter?documentNodeId=1930458723576033282&marketCode=documentCenter).
- Public specification listings for some 2024 third-generation CS75 PLUS 1.5T trims describe connected-car features and mobile-app remote functions such as door/window control, vehicle status, and location. These listings support that the vehicle family/trim may have connected services, but they do not document an API, account authorization method, or compatibility with a third-party client. See [ZOL 2024 third-generation 1.5T trim specifications](https://detail.zol.com.cn/1992/1991133/param.shtml) and [Dongchedi 2024 third-generation Champion Edition 1.5T specifications](https://www.dongchedi.com/auto/params-carIds-99427).
- A Changan ecosystem article describes Connect X and service APIs, but its scope is the vehicle software/connected-device ecosystem; it is not evidence of a public consumer remote-control API for this target vehicle. See [Gasgoo report on Changan Connect X](https://auto.gasgoo.com/news/202309/6I70360273C107.shtml).

### Updated conclusion

The vehicle's connected functions are plausible and the owner has independently confirmed the official app can lock/unlock it. However, public sources do not provide enough information to implement a safe third-party cloud client. The next technical prerequisite remains a legitimate, documented integration path or explicit authorization from Changan, plus read-only validation against this exact vehicle. Do not infer endpoint compatibility from the presence of app remote-control features.


## PCAP hostname triage

The owner's earlier PCAP notes included `incallapi.changan.com.cn` and `api.mr-mao.cn`. Public search results identify `incallapi.changan.com.cn` in connection with Changan's "智慧云控"/InCall service ecosystem. A separate public article by the operator of `mr-mao.cn` describes unrelated notification APIs, so the mere presence of `api.mr-mao.cn` in DNS/traffic does not establish that it is a Changan vehicle-control API. Treat both hostnames as traffic clues only; TLS traffic metadata alone does not reveal request paths, payloads, or authorization semantics.

A recently indexed community Changan integration page also describes model-specific cloud data and assets, including an `s301-18` model package. This reinforces that model-code mapping matters; it does not prove that the target 2024 third-generation CS75 PLUS uses the same model code or that every listed operation works on it. See [community Changan integration documentation](https://www.hass.wiki/plugins/changan).

## Next validation target

Before implementing any network client, identify the exact model/series code returned for this owner's vehicle through a legitimate, read-only session, and compare the fields with the official app. Do not assume `s301-18` applies to this vehicle.


## Further model and account findings

- The current public model summary for the 2024 third-generation CS75 PLUS identifies the series/model code as **C928** and lists 1.5T engine variants JL473ZQ7 / JL473ZQD. This is a useful candidate for cross-checking, not a confirmed code for the owner's exact VIN/trim or the code returned by Changan's cloud. Do not substitute the older community `s301-18` model package. See [CS75 model summary](https://en.wikipedia.org/wiki/Changan_CS75).
- Changan's published "智慧云控" privacy policy says its own app account may authenticate by mobile number plus SMS code (or other supported methods), and that adding a vehicle involves VIN collection and owner identity verification to enable connected-vehicle services. This is consistent with an account-based ownership entitlement model. It does not grant SmartAnPro access to those services or document a third-party API. See [Changan 智慧云控 privacy policy](https://iov.changan.com.cn/wiki/thread/view?tid=1266007975513829376).
- Changan's developer portal describes Connect X as an ecosystem with cloud/vehicle service capabilities, SDKs and APIs, but the public overview does not show that the user's specific CS75 PLUS can be enrolled for third-party remote lock/unlock. See [Connect X document center](https://open.sda.changan.com.cn/docCenter?documentNodeId=1930458723576033282&marketCode=documentCenter).

## Owner-side comparison checklist (no secrets required)

When the owner next uses the official app, compare only visible, non-secret values:

1. Exact vehicle series/trim label shown in Vehicle Management (do not share VIN, plate, account phone, or ID documents).
2. Whether the app shows a last-update timestamp for vehicle status.
3. Which read-only values are visible (odometer, fuel/range, tyre pressure, door/lock state).
4. Whether each value refreshes on demand or is only the last reported value.
5. Whether remote lock/unlock requests show a pending state and a separate final vehicle result.

Do not send screenshots containing personal identifiers, QR codes, VIN, licence plate, phone number, or account details. A redacted description of labels and whether a field exists is enough.

## Decision

The likely model-family code C928 is a research clue only. No official, publicly documented third-party consumer API or verified authentication flow for this exact vehicle has been established. The safe next step is written API/partner authorization from Changan or a supported SDK/API package for this exact model; until then, SmartAnPro remains an independent UI and must not attempt undocumented remote-control calls.


## Official developer-portal access check (2026-12-25)

- Changan's official developer documentation states that first-time access to the developer portal automatically completes registration after login. The documented login options include mobile-number plus SMS verification, or QR login with the Changan Topspace app. This is a developer-portal account flow, distinct from the owner's SmartAn vehicle account. See [official registration instructions](https://open.sda.changan.com.cn/docCenter?documentId=1927538615554580482&documentNodeId=&marketCode=documentCenter).
- The official portal lists separate developer resources for the document center, SDK downloads, API library, development tools, and developer support. Its public landing/document pages describe ecosystem and in-vehicle development capabilities, but do not expose a verified consumer cloud API contract for remote lock/unlock on the 2024 CS75 PLUS.
- Practical next gate: the owner can sign in to the official developer portal personally, then inspect whether the API library/SDK catalog contains a vehicle-cloud service explicitly covering the CS75 PLUS model family and owner-authorized remote commands. Do not share the SMS code or portal credentials in chat. If no such service/package is listed, ask Changan developer support for written confirmation and the correct partner/owner authorization process.
- Important scope distinction: the Connect X portal's public material emphasizes vehicle-side ecosystem development (scenes, cockpit UI, devices, SDK/API resources). It must not be assumed to be the same backend/API used by the consumer SmartAn/智慧云控 app for remote control.



## Official escalation route

- Changan's published Topspace/智慧云控 privacy contact page lists customer-service hotline **951999**. This is a general customer-service route, not a verified developer API support line. If the developer portal's support community does not expose a technical contact, ask the hotline to route the inquiry to the Connect X / developer-platform team. Do not send VIN, ID photos, account passwords, SMS codes, or control PINs through an unverified channel. See [Changan published contact details](https://cdnsrc.sda.changan.com.cn/content-center-api/static/rt/1734846618881409025).
- Ask one narrow question first: whether a privately owned 2024 third-generation CS75 PLUS 1.5T can be authorized for a third-party Android app to read vehicle status and issue remote lock/unlock commands through a documented API/SDK; if yes, request the official onboarding, model compatibility, owner-consent, and security-PIN requirements in writing.


## Official privacy-policy confirmation of vehicle-control entitlement (2026-12-25)

The official 智慧云控 privacy policy confirms that the consumer service supports remote vehicle functions such as locks, air conditioning, vehicle finding and sunroof, and states that users must add their vehicle and complete owner authentication before using connected-vehicle services. It also says remote lock use requires identity verification, with static password or fingerprint as available methods. The owner of this project has specified that their own official app uses an additional control PIN; SmartAnPro must preserve that verification requirement and must not replace it with a fake success callback. Source: [official 智慧云控 privacy policy](https://iov.changan.com.cn/wiki/thread/view?tid=1266007975513829376).

This confirms that the official consumer app has a protected remote-control entitlement, but it still does not publish a supported third-party API contract or grant this independent app access. The Connect X developer portal is a separate vehicle-side ecosystem and must not be confused with authorization to use the consumer cloud-control service.

A community-maintained Home Assistant integration currently documents model-specific behavior and protocol observations. These are reverse-engineering notes, not a Changan-supported SDK/API or authorization grant. They are not to be copied into SmartAnPro as a shortcut around official login, device risk checks, owner binding, or control-PIN verification. Use them only as evidence that compatibility and final vehicle-side command status are model-specific and require explicit validation.

## Current permission statement

The owner's consent authorizes development work on this project and use of information the owner deliberately provides. It does not itself authenticate SmartAnPro to Changan's servers, grant developer/partner API access, or authorize us to extract credentials from the official app. No account password, SMS code, VIN, token, cookie, or control PIN should be requested in chat. Any future integration must use an official documented authorization path and the owner's own consent within that path.

## Resolution attempt: official service scope verified (2026-12-25)

The official developer portal public overview and homepage were rechecked. They describe Connect X as an ecosystem for vehicle-side services, cockpit themes, scenes, devices, SDK downloads and APIs. The public material does not identify a third-party consumer-cloud endpoint or a supported API product for remotely controlling a privately owned 2024 CS75 PLUS. The portal's API library menu is not itself proof that the SmartAn/智慧云控 account service is exposed to third-party apps. Sources: [official document center](https://open.sda.changan.com.cn/docCenter?documentNodeId=1930458723576033282&marketCode=documentCenter), [official portal homepage](https://open.sda.changan.com.cn/).

The official 智慧云控 privacy policy independently confirms that the consumer app's remote lock, air-conditioning, vehicle-finding and sunroof functions require vehicle addition and owner authentication; remote lock requires an identity verification step. This establishes that the owner has an official protected service, but not that an unrelated app can call it. Source: [official 智慧云控 privacy policy](https://iov.changan.com.cn/wiki/thread/view?tid=1266007975513829376).

### Current blocker and exact request to Changan

The remaining blocker is not missing Android code. It is the absence of a documented, authorized third-party API entitlement for this vehicle/account. The official developer portal login is a personal phone/SMS or Topspace QR flow. The assistant cannot complete that identity challenge or accept the owner's SMS code, nor should credentials be pasted into chat.

Request for Changan developer support:

> 本人是2024款第三代长安CS75 PLUS 1.5T车主，已在官方智慧云控App完成车辆绑定及车主认证，并可正常远程锁车/解锁。现希望开发个人使用的Android客户端。请确认是否存在面向车主个人开发者的官方车辆云服务API/SDK，可在车主明确授权及保留原有控车密码二次验证的前提下，读取本车状态并执行远程闭锁/解锁？如有，请提供适用车型/年款清单、申请入口、授权流程、接口文档和测试环境；如无，请明确说明目前仅限官方App使用。

Until Changan supplies a documented API and grants access, do not implement calls against undocumented /app2/api/* endpoints, reuse official-app tokens/cookies, replay captured traffic, or claim control capability. This is a hard external authorization dependency, not something a user saying I authorize you can override.