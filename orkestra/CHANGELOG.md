# Changelog

## 1.12.95

_Released: 2027-01-01_

### Features
- add 4-point perspective interactive zones and category overlays (#2440)
- centralized issue management, sprints, N:1 GitHub sync, worker claims & agent token tracking (#2428)
- complete 2D room model editor, cloud sync, HEIC support and room-scoped DnD (#2358)
- complete 2D room photo, cloud sync, room_summary bg, feature flag & WalkMe (#2358)
- complete 2D room photo, cloud sync, room_summary bg, feature flag & WalkMe (#2358)
- add MCP OAuth 2.1, Muse Poppy, Google Home C2C, local HomeKit bridge & Integrations Hub UI (#2390)
- instant post-SSO SPA entry and non-blocking shell hydration (#2409)
- bidirectional Apple Watch sync and connection status card (#2392)
- wire 3D Home View routing, live persistence & WalkMe audio (#2371)
- enforce supported channels per category and replace channel labels with icon tooltips (#2381)
- live voice self-healing parity and one-tap chat recovery cards (#2356)
- enforce FREE send-only + push reply, paid two-way, and disable proactive alerts (#2379)
- finalize Android TV voice overlay flow and clean idle screen (#1258)
- add Echo Dot TECHO5 metadata and experimental Alexa Skill bridge (#1259)
- automated post-release smoke verification, video digest & Hebrew Telegram summary (#1953)
- restore integrations step with M2M OAuth proxy and feature flags (#2148)
- wire CarPlay & Android Auto settings, native bridges, and brain routes (#1823)
- support multi-home switching and per-home alerts (#1866)
- add tray icon, global voice hotkey, native notifications, and unified Clerk auth (#457)
- phase 4 WebGL budgets, instanced fixtures, Maestro focus & E2E proof (#2174)
- phase 4 WebGL budgets, instanced fixtures, Maestro focus & E2E proof (#2174)
- 3D home view phase 3 live HA states, direct controls & smart camera
- wire 2D room photo UI, hotspot editor, auth-safe media, and fail-closed RBAC
- add Maestro self-healing diagnostics, guarded auto-repair, and fast-path bypass (#2320)
- add Maestro self-healing diagnostics and guarded auto-repair (#2320)
- add shabbat_info and day_info widgets with Friday-only filter (#2322)

### Bug Fixes
- filter and deprioritize unavailable HA entities (#2362)
- resolve opaque entity ids and normalize create_ha_automation payloads (#2406)
- remove redundant fallback in serviceData spread (#2391)
- enable climate toggle on entity cards and fix widget mode menu portal (#2391)
- allow read-only HA automation import when write consent is denied
- exit edit mode on page navigation and block preview edit listeners (#2411)
- localize Meta AI guardrail reply across all 17 locales (#1867)
- wait for Clerk authLoaded in SsoCallback and clear home cache on logout (#2360)
- handle clock skew, Turnstile container, and auth timeouts (#2360)
- prevent false brain-offline latch after onboarding and handle tunnel status probe (#2368)
- bypass fast-path for automation creation and rule utterances (#2363)
- optimize large HA onboarding, gzip compression, entity caching & relay payload (#2365)
- sync home-anchored plans to Clerk, Brain READY, and local-addon Live Voice (#2361)
- attribute admin-portal feedback reports to developer across issue, triage, and telegram (#2347)
- resolve typecheck strictness and sync ResyncCameraStreamClientAction (#2320)
- preserve camera clipUrl, persist chat alerts, and add test-alert endpoint (#2335)
- show AI consent modal only on real AI usage or demo mode (#2267)
- show AI consent modal only on real AI usage or demo mode (#2267)
- hide delayed WalkMe spotlight ripple before animation starts (#2248)

### UI / UX & Improvements
- extract printCompactTable to keep registry.service under 1000 lines (#2365)

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- isolate localStorage in ConnectedHome3DPage test
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- call cleanup in WatchSyncHost.test.tsx afterEach (#2392)
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- add local IR runbook and Orkestra IR Remote Wizard spec (#2401)
- auto update working tree
- auto update working tree
- auto update working tree
- hide cameras card by default until redesigned (#2148)
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- configure Azure prod/staging env vars and update #1848 runbook (#1848)
- save pending changes before merge
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- save pending changes before merge
- auto update working tree
- save pending changes before merge

**Tickets:** #457, #1258, #1259, #1823, #1848, #1866, #1867, #1953, #2148, #2174, #2248, #2267, #2320, #2322, #2335, #2347, #2356, #2358, #2360, #2361, #2362, #2363, #2365, #2368, #2371, #2379, #2381, #2390, #2391, #2392, #2401, #2406, #2409, #2411, #2428, #2440

## 1.12.56

_Released: 2026-12-29_

### Features
- add Remote Family Member preset with camera, activity, and push privacy (#2280)
- polish single-command live replies, follow-up choices, chat history & speech language lock (#2273)
- polish single-command live capsule replies, follow-up choices & chat history persistence (#2273)
- add production hotfix workflow from release tags (#2281)
- isolate HA staging and production ports, mDNS, helpers, and frigate config (#2264)
- support scheduled VIP benefit delivery (#2269)
- add super admin feature flags, gradual rollout and telemetry (#2279)
- bulk category/zone actions, sub-scenarios, localized scopes & manual trigger bypass (#1987)
- add bulk category/zone actions and sub-scenario invocation (#1987)
- add Phase 2B 2D Quick-Fix, lazy multi-floor 3D viewport and device placement (#2172)
- per-pair opt-in switch mirror detection and switch_binding import (#1988)
- add end-to-end Maestro & Admin Portal home health check (#2310)
- refine zero-config fingerprints, parallel AI enricher & revert control tests (#2302)
- add zero-config fingerprinting, display name synthesizer, AI enricher and revert control (#2302)
- add localized default setup rooms, language refresh, and hide empty rooms (#2299)
- keep Unmapped button always clickable and support map-later flow (#2303)
- restrict FREE plan users to STT and text-only (disable live voice) (#2298)

### Bug Fixes
- pass numeric hostPort to resolveAutomationEnvironment in systemDiagnostics (#2264)
- repair automation-namespace test syntax and ActionDraft import (#1987)
- fallback to available locale captures in Visual Hub for tablet and mobile screens (#2251)
- fix program options fallback, control buttons, and error feedback (#2309)
- allow typing spaces in New Room modal inside EntityCard (#2283)
- eliminate UI lag, redundant re-renders and stacked blurs in setup wizard (#2285)
- unblock cold-start heuristic candidates and expose noCandidateReason diagnostics (#2297)
- ensure FREE subscription on home creation, surface VIP benefits in onboarding, and add admin home assignment (#2284)
- ensure baseline FREE subscription on home creation and surface VIP benefits during onboarding (#2284)
- remove leftover onPatchMember prop in HomeDetailPage (#2292)
- exclude hidden/settings-only devices from wizard step 4 completion gate (#2282)

### UI / UX & Improvements
- revert cloud-api language plasters & fix doc protocol name (#2273)
- cache entity search haystacks and show search spinner (#2285)

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- save pending changes before merge
- auto update working tree
- auto update working tree
- save pending changes before merge
- fix 8 persistent vitest and experimental e2e failures
- save pending changes before merge
- auto update working tree
- auto update working tree
- auto update working tree
- save pending changes before merge
- save pending changes before merge
- auto update working tree
- remove obsolete premium seat gating and admin toggle (#2292)
- auto update working tree

**Tickets:** #1987, #1988, #2172, #2251, #2264, #2269, #2273, #2279, #2280, #2281, #2282, #2283, #2284, #2285, #2292, #2297, #2298, #2299, #2302, #2303, #2309, #2310

## 1.12.39

_Released: 2026-12-28_

### Features
- add single-command Pre-Roll PCM buffering, mic-ready ping, and suppress Gemini output audio (#1769)
- single-command Maestro Live with local replyPool and 0-token fallback (#1769)
- detect local dev env, filter listScenarios by env, and force approval gate in non-prod (#1989)

### Bug Fixes
- wire env alias helpers and remove unused prefix constants (#1989)

### Maintenance & DevOps
- auto update working tree
- isolate staging and production HA automation namespaces (#1989)

**Tickets:** #1769, #1989

## 1.12.37

_Released: 2026-12-28_

### Features
- move anomaly rules to notifications with multi-condition UI & auto-save (#2259)
- configurable camera anomaly rules, local clips & alert dispatch (#2259)
- add media library picker to media_play step (#2241)
- add local vs server agent choice after issue creation (#2253)
- add Telegram CI failure alert with force-release and ticket actions (#2250)

### Bug Fixes
- resolve oxlint warning and complete 17-locale i18n parity (#2259)
- stop bypassing localAuthMiddleware on /api/activity and /api/presence (#2220)
- import adminTriggerLocalFeedbackAgent from adminFeedbackActions controller (#2253)
- refresh live frames with cache-busting and show updating banner (#2221)
- move CI failure metadata fields to SyncReleaseStageInput (#2250)

### Maintenance & DevOps
- auto update working tree
- save pending changes before merge
- auto update working tree
- save pending changes before merge
- i18n(admin): translate local vs server agent dispatch strings across all 17 locales (#2253)
- auto update working tree
- enforce zero lint warnings and strict unused TS checks in rg
- auto update working tree

**Tickets:** #2220, #2221, #2241, #2250, #2253, #2259

## 1.12.33

_Released: 2026-12-28_

### Features
- add 2D room photo view, normalized hotspots, brain storage & i18n (#2213)
- add 2D room photo view, normalized hotspots, brain storage & i18n (#2213)
- implement 3D home view phase 2A schema, cloud/brain sync & vision extraction (#2171)
- complete independent user config API, entitiesReady guard, and room category frames (#1957)
- ordered auto-flow grid and independent user config (#1957)
- enable Maestro management actions and live refresh during setup (#2209)
- remove X icon from WalkMe/Maestro bubble and dismiss on backdrop click (#2206)
- show clear sign-in required message in Maestro (#2207)
- refine billing WalkMe spotlight, VIP/free copy & HomeDetailsModal plan (#2208)
- show VIP benefit, active plan and trial CTA in Account step (#2208)
- add vehicle/EV dashboard widget, HA taxonomy, i18n, and WalkMe (#2200)
- canonical system-room filter, i18n category picker, home seeding and transparent footer (#2180)
- redesign watch layout settings with unified widget grid and add modal (#2180)
- add default digital assistant VoiceInteractionService and settings row (#1921)

### Bug Fixes
- guard expired session tokens, wire BrainSettings fetchFn, and persist avatarUrl (#2218)
- reduce top spacing and consolidate header in mobile settings subpages (#2219)
- use AuthenticatedRequest req.user.userId and brain getPairingStatus (#2171)
- support inverted covers, filter home speakers only, and unify editor UI (#2216)
- stabilize billing summary effect & test assertions (#2208)
- resolve Cloud actingUserId and handle 403 FEATURE_BLOCKED (#2204)
- actionable beh_ push actions/tag, activity decay tick, and proactive TTL regression test (#2184)
- resolve target shape and padding for trigger-walkme events (#2205)
- tighten circular spotlight ring padding on TopBar icon buttons (#2205)
- align unanswered cognitive suggestion TTL with 60m backend expiry
- update welcome 3D snapshots and fix wizard discovery JWT key (#2149)

### UI / UX & Improvements
- extract AdvancedMediaPlayerWidgetView and MediaBrowserModalView (#1999)

### Maintenance & DevOps
- save pending changes before merge
- auto update working tree
- save pending changes before merge
- save pending changes before merge
- auto update working tree
- auto update working tree
- save pending changes before merge
- auto update working tree
- auto update working tree
- save pending changes before merge
- auto update working tree
- remove stray orkestra@1.12.21 file and obsolete billing MP3s (#2208)
- auto update working tree
- update dashboardGuideScript widget hint count to 25/49
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- migrate remaining ubuntu-latest workflows to self-hosted runners (#2203)
- update llm-context workflow rules
- auto update working tree

**Tickets:** #1921, #1957, #1999, #2149, #2171, #2180, #2184, #2200, #2203, #2204, #2205, #2206, #2207, #2208, #2209, #2213, #2216, #2218, #2219

## 1.12.12

_Released: 2026-12-27_

### Features
- replace welcome screen icon with 3D brand icon (#2181)
- HA-native automations parity for sun offset, weekdays, multi-trigger, seconds delay, and cover stop (#1986)
- VIP home benefits management, glass UI, autocomplete & notifications (#2163)
- external automations importer framework & Tuya wizard (#1985)
- add cover numeric input, card context menu, and editor shortcuts (#1995)
- add room/zone management and HA integration/add-on admin tools (#2011)
- expose Zigbee/Matter direct pairing tool and post-install summary card (#2010)
- dynamic tool filtering and feedback tool consolidation for Vertex 40-tool limit
- render interactive HA Config Flow and QR card in chat (#2009)
- add diagnose_home_health tool and integration recovery actions (#2008)
- real-app visual proof, layout bridge wiring & E2E real-app guardrail (#2007)
- conversational dashboard layout control with undo (#2007)
- keep expired guest homes visible with rejoin view, expired badge and remove action (#2156)
- keep expired guest home selectable with rejoin view and expired badge (#2156)
- smartwatch home widgets parity and isolated watch JSON config (#1851)
- add HA device discovery & onboarding scan from Mapping (#2149)

### Bug Fixes
- deliver chat + push for all automations and enforce inApp chat toggle (#2183)
- sync capsule replies, keep input focused, and fix Vertex tool schema & 40-tool cap (#2179)
- align Maestro text capsule feedback and sync with chat (#2179)
- keep fallback targets flush at 0px and scope cue padding (#2162)
- add selective 8px spotlight padding for tight and circular targets (#2162)
- localize external import strings across all 17 locales (#1985)
- use GitHub REST API instead of GraphQL in release and CI auto-merge (#2186)
- fix YAML indentation in release.yml PR_BODY (#2186)
- fix admin release trigger, CI action_required block, and live pipeline tracking (#2186)
- resolve brain-gateway typecheck errors in haAdmin and homeStructure tools (#2011)
- expose renderHaFlowCard on ChatPanelProps (#2009)
- sync localJwt immediately on token update and harden watch snapshot cache
- remove 3-4000 char limit with non-blocking confirm modal (#2139)
- remove 3-4000 char limit on remote tasks and feedback (#2139)
- add quickAction mock in watch routes test and use GlassSwitch onCheckedChange (#1851)
- sync and render user avatar URL across cloud, brain, and local-addon (#2135)
- skip background home roster calls on /app/pair before pairing (#2146)
- constrain desktop settings flex container for vertical scroll (#2145)
- constrain desktop settings flex container for vertical scroll (#2145)
- bundle walkme MP3 assets and resolve HA Ingress audio base path (#2143)
- guard optional scrollIntoView in PairingGuideShell (#2141)
- prevent pairing overlay from blocking clicks on /app/pair (#2141)
- stop /guest/join redirect loop and allow FREE cloud relay (#2142)
- enforce WizardGuard on calibration and clean unpair redirect (#2140)
- zero-touch Supervisor MQTT, go2rtc host, and Frigate Safe Mode verification (#2138)

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- save pending changes before merge
- auto update working tree
- preserve existing myFeedback unit tests alongside consolidated manage_my_feedback tests
- save pending changes before merge
- auto update working tree
- add 3D home view discovery & floorplan-to-3D spec (#2022)
- auto update working tree
- save pending changes before merge
- auto update working tree
- save pending changes before merge
- add addon avatar visual proof spec and register in domain-map (#2135)
- clean up boot/reconnect log noise and remove stray root files (#2147)
- silence Energy DEBUG spam, boot noise, and WhatsNew wizard logs (#2147)
- remove unused buildGuestExpiredJoinPath and consolidate e2e domain-map
- fix experimental visual proofs and remove obsolete flaky proofs

**Tickets:** #1851, #1985, #1986, #1995, #2007, #2008, #2009, #2010, #2011, #2022, #2135, #2138, #2139, #2140, #2141, #2142, #2143, #2145, #2146, #2147, #2149, #2156, #2162, #2163, #2179, #2181, #2183, #2186

## 1.10.239

_Released: 2026-12-26_

### Features
- add context-aware quick presets and localize arrival conditions (#2119, #2122)
- gate local Stage 1 behind approval, harden Cloud Stage 0 triage, and enforce in agent commits (#2127)
- add door lock/close, active speaker stop/off, and leaving-home vacuum preset (#2057)
- add solar offset explanation and shared GlassDurationInput (#2112)
- start week on Sunday for Hebrew/Israel locale across weekday and date pickers (#2113)
- unify arrival rule editor modal with 3-step scenario editor (#2111)
- enable full-size zoomable screenshot lightbox in RemoteTaskCreateModal (#2054)
- add Quick Feedback action to '+' Quick Create menu (#2041)

### Bug Fixes
- align baseline-patterns integration test with #2107 read-only synthesis (#2107)
- align CustomScenariosPanel tests with 3-step Magic Words editor
- deduplicate header, unify touch scroll, and add fullscreen mobile builder (#2120, #2121, #2124)
- add full 17-locale translations and winter exception for de/nl (#2119, #2122)
- layer entity modal above picker, LIFO Escape, and add device icon tooltip (#2118)
- use system accent color for camera recognition save confirmation (#2110)
- stop legacy baseline/mined/sequence writers from recreating HA Scenario rows (#2107)
- open dedicated media control modal from Media Live Activity deep link (#2040)
- set floating orb spotlight padding to 20px and update tests (#2066)
- align and style maestro orb spotlight ring (#2066)
- resolve flaky dispatcher timeout, UnifiedTaskCard layout assertion, and video guardrail
- fix away presence detection and debug push reporting (#2025)
- preserve hash query on boot sync and prevent focus highlight reset (#1994)

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- auto update working tree
- save pending changes before merge
- remove stuck scenario picker proof spec (#2118)
- auto update working tree
- auto update working tree
- save pending changes before merge
- auto update working tree
- save pending changes before merge
- auto-save and push pending changes after 10s in sm
- save pending changes before merge
- auto update working tree
- save pending changes before merge
- auto update working tree

**Tickets:** #1994, #2025, #2040, #2041, #2054, #2057, #2066, #2107, #2110, #2111, #2112, #2113, #2118, #2119, #2120, #2121, #2122, #2124, #2127

## 1.10.224

_Released: 2026-12-26_

### Features
- add real-time search input to Scenarios & Automations (#2044)
- add optional auto-off duration timer to turn-on actions (#2053)
- redesign feedback compact cards to prevent clipping (#2055)
- local 0ms automation list fast-path & clickable edit modal (#2005)
- add quick feedback button to TopBar and default platform to general (#2062)
- unified UI action catalog, maestroContextStore & ScreenContext v2 (#2006)
- wire Cloud PM triage, GitHub issue sync, fleet failover & local Azure fallback (#2027)
- wire Run CI in Telegram & Admin Portal and clean #2027 split (#1837, #2027)
- add cloud PM triage, GitHub issue sync, fleet failover, agent PRs & remote Run CI (#1837)
- complete Wear OS bridge/UI and watchOS RTL, localization, refresh & complications (#1853)
- autonomous agy implementation (#1980)
- autonomous agy implementation (#1980)
- sync periodic watch snapshots in WatchSyncHost (#1853)
- sync periodic watch snapshots in WatchSyncHost (#1853)
- add built-in feature access controls and nested scope rows (#1968)
- admin feature blocking phase 2 UI, local-addon parity & WalkMe (#1968)
- autonomous agy implementation (#1950)

### Bug Fixes
- wire cover inversion into compileScenario and default cover position/tilt in scenario builder (#2048)
- apply inverted cover settings in HA-native automation compiler and decompiler (#2048)
- collapse automation improvement suggestions banner by default (#2043)
- reorder UnifiedTaskCard header so title sits next to icon and kind label below (#2047)
- move granted consent status to minimalist shield icon next to filter (#2045)
- polish search header layout and test selectors (#2044)
- stack footerMeta on dedicated single-line row in GlassScenarioCard (#2046)
- fix whitespace split regex in usePortalUserIdentity (#2042)
- resolve user avatar & display name reliably in PortalUserButton (#2042)
- fix EditTaskModal test mock, e2e selector, and i18n parity (#2050)
- skip unsaved changes dialog when unchanged or empty (#2050)
- open arrival scenarios in ArrivalRuleEditorModal instead of empty EditTaskModal (#2051)
- convert Scenario Builder actions to ordered sequential steps (#2049)
- enforce LTR order (Hours/Min/Sec) on solar offset grid (#2052)
- redesign sun trigger offset inputs with Glass UI and localize Hours/Min/Sec (#2052)
- resolve dishwasher entities dynamically from live HA state
- use apiFetch for cleared action, support intensiv program and running/paused states
- wire arrival/departure transitions, heartbeat arrival & debug push observability (#2056)
- improve mobile responsive layout and stack consent banner (#2060)
- normalize AC/boiler types and add APNs push-to-start (#2061)
- include written and path in saveFrigateCameraSelection return type (#2067)
- wire isVisionEnabled in vision-train-upload and clean architecture doc (#2067)
- sanitize frigate.yml camera keys, enable config:rw and unify isVisionEnabled (#2067)
- sync liveProtocol tool description and live instruction test (#2058)
- always execute explicit turn-off for stateless/IR and unknown-state devices (#2058)
- enable vertical scrolling on HA add-on Scenarios & Automations settings page (#2064)
- enable vertical scrolling on HA add-on Scenarios & Automations settings page (#2064)
- smooth scroll tracking for GlassTooltip and WalkMe overlays (#2063)
- harden Maestro automation improvement rules and prune stale suggestions (#2065)
- refine TopBar quick feedback tooltip placement and spacing (#2062)
- enforce native sun trigger schema and prevent create_scenario error hallucination (#2029)
- keep circular spotlight borderRadius for dashboard-maestro-orb (#2006)
- fix regex guardrail, prevent core/experimental spec duplication, and sync docs (#2032)
- revive dismissed drafts on create, fix focus highlight timer & live Maestro refresh (#1994)
- persist live voice transcripts from orb and return clickable scenario link (#2002)
- register WatchLocalization, sync active language, fix Kotlin smart-cast & restore #1852 docs (#1852, #1853)
- read ffmpeg blackdetect from stderr, align hstack height, and fix visual-proof spec (#1980)
- read ffmpeg blackdetect from stderr, align hstack height, and fix visual-proof spec (#1980)
- normalize HA service names in automation tool patchers (#1991)
- normalize HA service names and default chat automations to auto (#1991)
- prevent hidden_id leak in automation list and false cloud disconnect on create (#1992)
- use warning semantic tokens and fix visual-proof e2e spec (#1950)
- support multi-device actions and device_ids in create_scenario (#1993)

### UI / UX & Improvements
- optimize rt runner with smart domain selection and RECORD_PROOF video gating (#2032)

### Maintenance & DevOps
- scope EditTaskModal unsaved-changes proof selectors to dialog (#2050)
- save pending changes before merge
- save pending changes before merge
- add SolarTriggerPanel offset UI and 17-locale coverage (#2052)
- save pending changes before merge
- save pending changes before merge
- auto update working tree
- auto update working tree
- align pre-flight-validation unknown turn_off test with #2058 and clean #2067 doc (#2058, #2067)
- add automated release verification, video digest & Hebrew Telegram summary architecture (#1953)
- save pending changes before merge
- auto update working tree
- save pending changes before merge
- update collaboration workflow in llm-context.md
- save pending changes before merge
- sync unit, e2e experimental, and visual snapshot tests
- sync 6 unit test suites and visual-hub admin locale keys with latest behavior
- add ordered auto-flow layout & independent user config spec (#1957)
- save pending changes before merge
- auto update working tree
- consolidate repo documentation and remove obsolete specs (#1956)
- consolidate repo documentation and remove obsolete specs (#1956)
- consolidate repo documentation and remove obsolete specs (#1956)
- consolidate repo documentation and remove obsolete specs (#1956)
- auto update working tree
- wire Apple Watch Xcode target, Fastlane signing & Wear OS AAB release pipeline (#1852)
- add deep UI, HA management & onboarding integration blueprint (#1955)
- save pending changes before merge
- auto update working tree
- curate storybook catalog for widgets, modals & glass design system (#1979)
- curate storybook catalog for widgets and glass design system (#1979)

**Tickets:** #1837, #1852, #1853, #1950, #1953, #1955, #1956, #1957, #1968, #1979, #1980, #1991, #1992, #1993, #1994, #2002, #2005, #2006, #2027, #2029, #2032, #2042, #2043, #2044, #2045, #2046, #2047, #2048, #2049, #2050, #2051, #2052, #2053, #2055, #2056, #2058, #2060, #2061, #2062, #2063, #2064, #2065, #2067

## 1.10.207

_Released: 2026-12-23_

### Features
- add Tuya OpenAPI automations export script and access guide (#1954)
- enforce built-in feature blocking across core-logic, cloud-api, and brain-gateway (#1967)
- align WalkMe card entrance animation and spotlight reduced-motion (#1962)
- add subtle Web Audio micro-sound engine wired to soundEffects (#1961)
- unify design tokens, system opacity scale, Heebo typography and i18n polish (#1959)
- wire global reducedMotion to DOM and fix globals.css animations (#1960)
- polish WidgetCard tactile feedback, migrate ModalShell to GlassModal, and tokenize GuestCountdown (#1958)
- generalized device-to-device action linking with cycle detection, hop guards, and domain semantics (#816)
- generalized device-to-device action linking with cycle detection, hop guards, and domain semantics (#816)
- add room statistics panel, activity timeline & visitors (#1914)

### Bug Fixes
- resolve domain-aware gate open service and add relay diagnostics (#1951)
- end-to-end UX polish, custom phrase alias matching & hub actions (#1808)
- end-to-end UX polish, custom phrase alias matching & hub actions (#1808)
- use mobile sheet placement for GlassModal dialogs and fix LTR alignment in FeedbackDetailModal (#1958)
- filter ScheduledTask payload in JS for strict Prisma typecheck (#1920)
- isolate boiler chat session, timer_control fixture, and scheduled tasks (#1920)
- remove BrandIcon from MobileTopBar so mobile keeps wordmark only (#1949)

### Maintenance & DevOps
- save pending changes before merge
- save pending changes before merge
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- add admin feature & built-in app blocking architecture spec (#1279)
- add Sprint 7 and Sprint 8 to ticket CLI and cloud-api schedule
- auto update working tree

**Tickets:** #816, #1279, #1808, #1914, #1920, #1949, #1951, #1954, #1958, #1959, #1960, #1961, #1962, #1967

## 1.10.190

_Released: 2026-12-22_

### Features
- autonomous agy implementation (#1941)
- autonomous agy implementation (#1933)
- autonomous agy implementation (#1929)
- zero-touch Frigate/MQTT/face provisioning and camera selection UI (#1899, #1900)
- expandable Maestro Guides categories and granular per-step reset (#1930)
- group modal by rooms with search, disambiguation & multi-select (#1934)
- show member avatars, tooltips and person details modal in EntityActivityLog (#1912)
- add quick automation button for sensors in mobile settings (#1657)
- live scheduled tasks, unified notifyPolicy & automations WalkMe (#1855)
- live scheduled tasks, unified notifyPolicy & automations WalkMe (#1855)
- public TestFlight & App Store distribution pipeline and dynamic download config (#1771)
- public TestFlight & App Store distribution pipeline and dynamic download config (#1771)
- unified Scenarios Hub with kind filters, badges & live tasks strip (#1886)
- add background on-device Hey Maestro wake-word foreground service (#1257)
- add background on-device Hey Maestro wake-word foreground service (#1257)
- enforce 17-locale text-to-audio parity guard in rg and CI (#1908)
- add unified enriched entity statistics across all component modals (#1825)

### Bug Fixes
- fix visual-proof e2e spec and sync switch-binding docs (#1933)
- prevent HA Ingress 401 races and transient errors from sticking on login (#1926)
- match TopBar BrandIcon size (h-7 w-7) to avatar and fix visual-proof spec (#1929)
- polish What's New copy and prevent endless daily tip repetition (#1881)
- localize iosTestFlightBadge in de, pl, sv, tr (#1771)
- wire kindBadge prop on GlassScenarioCard & complete 17-locale i18n (#1886)
- bail out of worker startup when foreground promotion fails (#1257)

### UI / UX & Improvements
- split MaestroOrbHost into useOrbWhatsNew and useOrbMessageDispatch (#1881)

### Maintenance & DevOps
- auto update working tree
- save pending changes before merge
- downgrade noisy routine logs to debug and rate-limit repeated warnings (#1741)
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- align scenario chat E2E specs with in-place modal (#1883)
- auto update working tree
- auto update working tree
- save pending changes before merge
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- fix CI yaml indentation, clean script imports, and drop unrelated boiler spec edit (#1908)
- auto update working tree
- preserve ui-components exports in mocks

**Tickets:** #1257, #1657, #1741, #1771, #1825, #1855, #1881, #1883, #1886, #1899, #1900, #1908, #1912, #1926, #1929, #1930, #1933, #1934, #1941

## 1.10.171

_Released: 2026-12-22_

### Features
- automated Paddle & Apple price sync with sanity guards, Telegram approval & alerts (#1835)
- complete ElevenLabs audio cache for ar, hi, ko, ru, tr (#1896)
- tighten proactive suggestions pre-flight, phrasing and feedback loop (#1807)

### Bug Fixes
- route remote /api/services & /api/entities via direct cloud relay and surface modal errors (#1901)
- prevent WKWebView white safe-area gaps after exiting camera fullscreen (#1826)
- prevent WKWebView white safe-area gaps after exiting camera fullscreen (#1826)

### Maintenance & DevOps
- auto update working tree
- unify Sprint 6 name and remove Sprint 6 (Hardware)
- centralize locale SoT and remove hardcoded Hebrew fallbacks (#1785)
- auto update working tree

**Tickets:** #1785, #1807, #1826, #1835, #1896, #1901

## 1.10.164

_Released: 2026-12-21_

### Features
- add 32kbps ElevenLabs audio cache for de, fr, it, nl, pl, pt, sv (#1789)
- add ScenarioKindAdapter registry, legacy arrival migration, and unified automations spec (#976)
- expose notifications tab in kiosk, fix baseline guard & add visual proof (#1889)
- add device-class filtering, staleness sweeper, and debug alerts (#1889)
- calibrate proactive engine, wire V2 dispatcher & cleanup legacy scenarios (#1717)

### Bug Fixes
- wait for HA Ingress auth hydration and silent bootstrap before showing login (#1880)
- resolve real add-on slug before triggering Supervisor update (#1879)
- route debug settings via SmartNetwork, gate heartbeat deviceClass & fix push messageId (#1889)
- serialize and hydrate cognitive matrix triggers in scenario editor (#1885)
- fix manual scenario execution and automation run Chat/Push alerts (#1885)
- harden HA Supervisor provisioning timeout recovery and white-label copy (#1841)

### UI / UX & Improvements
- split haDraftAdapter into focused modules for file-size guard (#1885)

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- auto update working tree
- add production provisioning inventory and go-live checklist (#1868)
- auto update working tree
- auto update working tree
- auto update working tree
- stabilize flaky Vitest and Playwright boiler chat tests (#1871)

**Tickets:** #976, #1717, #1789, #1841, #1868, #1871, #1879, #1880, #1885, #1889

## 1.10.153

_Released: 2026-12-20_

### Features
- full ecosystem onboarding, Tuya QR, HA selectors, Zigbee/Matter & re-auth (#1832)
- implement official Meta Cloud API integration and remove legacy whatsapp-web.js (#1845)

### Bug Fixes
- Glass UI, 17-locale i18n, TopBar, tab gating & guest My Homes for expired guest rejoin (#1874)
- upgrade Android Kotlin to 2.1.20 for RevenueCat R8

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree

**Tickets:** #1832, #1845, #1874

## 1.10.150

_Released: 2026-12-20_

### Features
- add Apple IAP (RevenueCat) subscriptions, staging/prod CI split & cloud sync (#1861)
- add Apple IAP (RevenueCat) subscriptions & cloud sync (#1861)
- add native Sign in with Apple for iOS (Guideline 4.8) (#1860)
- add native Sign in with Apple for iOS (Guideline 4.8) (#1860)
- fix brain ha.service imports, cloud watch relay, and watchOS sync refresh
- add Apple Watch & Wear OS companion app, /api/watch APIs, and phone-to-watch sync (#1195)
- set ILS localPrices to ~3x USD and add regional/zero-decimal currencies (#1820)
- autonomous white-label smart vision engine setup with preflight checks (#1818)
- add Polish (pl) locale and full-repo i18n parity checks
- route gemini-free fallback via gemini CLI with isolated home (#1804)
- connect self-hosted agent to gemini-free token pool (#1804)
- unify plan-limits.json localPrices SoT with Paddle price sync (#1820)
- add HA device discovery modal in layout settings and fix chat onboarding intent routing (#1256)
- polish HomeDetail glass UI, modularize page, format dates, and replace native select (#448)
- polish and unify icon system tokens across platforms (#444)
- polish and unify icon system tokens across platforms (#444)
- add quiet automation run notifications with anti-spam, deep link, and quick actions (#1763)
- rename top tier to Premium and fix i18n allowlist (#1762)
- update pricing tiers to Basic () / Plus () / Pro () with annual default (#1762)
- finalize Gemini verifier fail-open creds and camera detection badge hover UX
- wire camera detection UI, Gemini verifier toggle, and Maestro snapshot cards
- add Maestro camera event queries, snapshot cards & detection settings UI (#1230, #1231)
- implement unified camera detection wave 1 (#1226 #1558 #1227 #1228 #1229) (#1226, #1227, #1228, #1229, #1558)
- implement unified camera detection wave 1 (#1226 #1558 #1227 #1228 #1229) (#1226, #1227, #1228, #1229, #1558)

### Bug Fixes
- unwrap Capacitor Purchases proxy and add glass purchase success modal with polling (#1861)
- use apiFetch in camera detection settings and fallback room matching in query_camera_events
- use transparent glass surface for SystemUnpairCard (#1720)

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- align DUO yearly ILS assertion in paddleSyncPrices.test.ts (#1820)
- add official WhatsApp Meta Cloud API spec (#1803)
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- save pending changes before merge
- auto update working tree
- auto update working tree
- auto update working tree
- add ecosystem apps matrix, per-platform UX spec & unified device management (#1196)
- save pending changes before merge
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- harden R8 resource keep rules, regression tests, and release verification docs (#1730)
- save pending changes before merge

**Tickets:** #444, #448, #1195, #1196, #1226, #1227, #1228, #1229, #1230, #1231, #1256, #1558, #1720, #1730, #1762, #1763, #1803, #1804, #1818, #1820, #1860, #1861

## 1.10.130

_Released: 2026-12-16_

### Features
- add cancel task button to Telegram live card (#1767)
- autonomous agy implementation (#1742)
- autonomous agy implementation (#1743)
- autonomous agy implementation (#1786)

### Bug Fixes
- stack backup and live logs controls on mobile and remove magic words from mobile settings hub (#1766)
- move database backup down and remove magic words card in brain settings (#1766)
- isolate Vertex env to fallback attempt and clear default model (#1786)
- update locale count assertion to 16 after adding Swedish (#1777)

### Maintenance & DevOps
- use real concurrent SQLite writes in HA event-storm test
- assert update.* quarantine in dirty-home discovery (#1742)

**Tickets:** #1742, #1743, #1766, #1767, #1777, #1786

## 1.10.127

_Released: 2026-12-15_

### Features
- adapt modals for phone viewports with dvh, safe-area insets, and body scroll lock (#1764)
- add custom notification sounds and channel routing across iOS, Android, cloud-api, and brain-gateway
- add Swedish (sv) language support and new-language playbook (#1777)
- add Swedish (sv) language support and new-language playbook (#1777)
- glassy floating capture bar with cancel+X label (#1765)
- add floating screen capture bar for deferred feedback screenshots (#1765)
- sort open feedback buckets oldest-first for urgency (#1768)
- separate user-action vs agent tasks, add hourglass age badge, and hide closed tickets by default (#1768)
- embed live debug toggle in server update card & add audit log (#1775)
- runtime debug log toggle with 15m TTL & live log viewer (#1775)
- enable guest web remote control, GPS proximity radius, and LAN-only handoff (#1600)
- autonomous agy implementation (#1770)
- autonomous agy implementation (#1757)

### Bug Fixes
- wait for user-config PUT in time-format spec and align locale in lock visual proof
- native iOS WKWebView screen capture and modern-screenshot fallback (#1765)
- model fallback chain, waiting_quota visibility, descriptive branches, and English-only issues (#1782)
- add agy model fallback chain and waiting_quota cooldown visibility (#1782)
- embed primary screenshot inside Telegram Live Card (#1754)
- harden appearance identity fallback and cover personal prefs overlay in resolved route test (#1770)
- unify canonical user identity for per-user appearance sync across cloud, brain, and local-addon (#1770)
- refine lock modal min-height scroll safety and async lock test (#1392)
- fix lock control overlap and unify lock device/entity type (#1392)

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- enforce LOG_LEVEL, clean noisy prod logs & add error rate-limiting (#1744)

**Tickets:** #1392, #1600, #1744, #1754, #1757, #1764, #1765, #1768, #1770, #1775, #1777, #1782

## 1.10.112

_Released: 2026-12-14_

### Features
- autonomous agy implementation (#1747, #1751)
- stream live pipeline logs and open partial Draft PR on gate failure
- stream live pipeline logs and open partial Draft PR on gate failure
- habit-driven & hardware-aware proactive suggestions (#1740)
- add activity_insights notification category and 15-locale i18n (#1739)
- add personal activity insights, monthly KPI stats, anomaly detector, and mute controls (#1739)
- refine shower/sleep inference, bedroom leisure suppression, and remote control filtering

### Bug Fixes
- map activity_insights android notification channel (#1739)
- preserve live messages when chat scope hydrates (#1735)
- auto-init isolated macOS keychain, add Stage 0 & idle logs, and focus Telegram triage digest
- split StateRowTrack layout, align morning wake-up, and fix typecheck
- align timeline projection, room types, night sleep & kiosk exclusion (#1710)
- preserve live replies when delayed history sync resolves (#1735)
- defer blob URL revocation on database backup download

### Maintenance & DevOps
- auto update working tree
- stabilize boiler chat navigation and confirm click (#1735)

**Tickets:** #1710, #1735, #1739, #1740, #1747, #1751

## 1.10.102

_Released: 2026-12-14_

### Features
- add ticket reset & unclaimed open re-examination with centralized cloud Telegram delivery (#1723)
- local-only AI agent pipeline, atomic ownership claims, 60s watchdog & explicit code-reading remote agent (#1723)
- update Orkestra 3-arc app icon across all platforms (#1559)
- modularize cross-platform brand icon generator and Play Store publisher (#1559)

### Bug Fixes
- expose admin DB backup in local-addon, guard remote relay, and include env/version in filename (#1725)
- import asRecord and LockedFeedbackRow in agentTaskClaimReset.service.ts (#1723)

### Maintenance & DevOps
- enable R8, native debug symbols, and optional hardware features (#1726)
- account for codeFiles fetch calls in githubRepoContext cache test (#1723)
- auto update working tree
- add agent and agn shortcuts for self-hosted daemon
- remove unused Figma export SVG (#1559)
- auto update working tree

**Tickets:** #1559, #1723, #1725, #1726

## 1.10.96

_Released: 2026-12-13_

### Features
- support viewing, replying to, and deleting user feedback reports in Maestro Chat (#1531)
- add admin SQLite database backup download (Refs #1707) (#1707)
- add admin SQLite database backup download for diagnostics (Refs #1707) (#1707)
- autonomous agy implementation (#1677)
- expose system info and maintenance safely for guests (#1599)
- autonomous agent implementation (#1593)
- add language request side drawer, search/filter, and AI ticket promotion (#1633)

### Bug Fixes
- resolve LocalMember cloudUserId and ChatPanelProps onCaptureScreenshot typecheck (#1531)
- use LoadingOverlay in TenancyGate instead of text spinner (#1603)
- wire GridWidgetCard QuickActionEditor to quickActionPreferencesStore (#1583)
- persist wizard nickname, cache onboarding TTS & prevent WalkMe replay (#1596)
- block GUEST/FAMILY_MEMBER access to security route and spaces (#1601)
- show app download fallback modal when Open in App fails on mobile (#1602)
- isolate production (main) and staging (dev) across release center and telegram
- always send local MP4 video to Telegram even when live card synced (#1660)
- render WindOrbLoader with smooth radial gradients for Safari WebKit (#1694)
- unblock Safari/iPhone Google OAuth callback and add timeout recovery (#1630)
- enforce strict merge guards and reopen sync in ticket lifecycle (#1691)
- fix runFeedbackTriageAndNotify bump option typing and test
- force ipv4first DNS and bump telegram live card on manual triage resend
- route all Telegram alerts via cloud-api and unify Language Request card (#1686)

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- save pending changes before merge
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- save pending changes before merge

**Tickets:** #1531, #1583, #1593, #1596, #1599, #1601, #1602, #1603, #1630, #1633, #1660, #1677, #1686, #1691, #1694, #1707

## 1.10.79

_Released: 2026-12-13_

### Features
- autoload .env.agent and gh auth token in daemon

### Bug Fixes
- prevent duplicate repoRoot quoting in resolveExecutorCommand and quote agent.env.example cmds

## 1.10.77

_Released: 2026-12-13_

### Features
- refine modal, default switch filtering, and kebab navigation (#1636)
- fix active devices flicker, add full active devices modal & mobile live activity deep-link (#1636)
- autonomous agy implementation (#1634)
- autonomous agy implementation (#1659)

### Bug Fixes
- align agent PR format, Telegram direct tasks/replies, hybrid Stage 0 triage, and deduplicated screenshots (#1675)
- isolate worktree shared dirs with APFS copy-on-write clones instead of symlinks (#693)
- remove covers category from climate page (#1635)
- mock mail-calendar client and hoist mocks in chat-context-builder test (#1670)

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- auto update working tree
- remove em-dash from customScenarios locale strings (#1659)
- remove worktree symlinks from #1634 branch (#1634)
- auto update working tree

**Tickets:** #693, #1634, #1635, #1636, #1659, #1670, #1675

## 1.10.70

_Released: 2026-12-13_

### Features
- add 4-dot feedback lifecycle stepper, priority sorting, glow cards, Telegram sync & gf CLI

### Bug Fixes
- replace em-dash in feedbackSubstage_FAILED across locales

### Maintenance & DevOps
- align cursorRunPoller tests with single-message Telegram updates
- auto update working tree
- align lifecycle & single-message Telegram card tests

## 1.10.69

_Released: 2026-12-12_

### Features
- unify 3-stage local agy pipeline with session resume and advisory PR risk report (#1640)

### Bug Fixes
- move useSystemInfo before early return in SettingsHub (#1570)
- prevent brain-gateway tsx watch restarts in E2E & auth unlink spec (#1640)
- symlink service generated/node_modules and quote executor path in worktree-runner (#1640)
- polish speaker entity modal, open entity settings on widget tap & remove legacy MediaAdvancedModal (#1570)
- align speaker entity player with MediaAdvancedModal and fix mobile entity settings clipping (#1570)
- confirm wizard unlink, send auth before clearing jwt & wipe local admin profile

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- replace remaining gemini CLI reference with agy in llm-context
- auto update working tree

**Tickets:** #1570, #1640

## 1.10.62

_Released: 2026-12-12_

### Features
- add multi-account priority pool with quota-exhaustion ticket requeue (#1625)

### Bug Fixes
- default login-account.mjs to agy and handle spawn errors (#1625)
- strip .env.agent secrets from rt test environment

### Maintenance & DevOps
- add unit tests for multi-account pool rotation and quota requeue (#1625)

**Tickets:** #1625

## 1.10.61

_Released: 2026-12-12_

### Features
- unify self-hosted agent Telegram cards via cloud-api agent-sync (#1564)
- add automatic Stage 1 planning and clean SIGINT exit to self-hosted agent (#1564)

**Tickets:** #1564

## 1.10.59

_Released: 2026-12-12_

### Features
- add UI visual-proof gate and Playwright runner to worktree-runner (#1618)
- enforce feature-specific Playwright visual-proof specs in self-hosted dev agent (#1618)
- autonomous agent implementation (#1608)
- wire cloud auth, strict per-user OAuth, mail FSM guard & debug logs
- add unified Cloud OAuth Email & Calendar integration for Google & Outlook (#456)

### Bug Fixes
- fix deterministic E2E and daemon unit test failures (#1614)

### Maintenance & DevOps
- isolate pr-visual-proof test from ambient GITHUB_TOKEN (#1564)
- add atomic GitHub ref locking and stale lock reclamation to daemon (#1564)
- fallback to Telegram when Stage 1 cloud sync returns 404 or fails (#1564)
- require approved AI Stage 1 plan before self-hosted execution (#1564)
- default self-hosted executor to Antigravity CLI (agy) (#1564)
- add Gemini CLI executor, repo instructions, /ticket command and workflow optimization doc (#1564)
- auto update working tree
- auto update working tree

**Tickets:** #456, #1564, #1608, #1614, #1618

## 1.10.48

_Released: 2026-12-11_

### Features
- rename Media Player sources button label to Media (#1591)
- unify Maestro orb and model connection across all pages and local-addon (#1587)
- use developer triage email and show Developer badge for admin-opened feedback (#1585)
- persist LAN camera auto-play state across dashboard visits
- persist LAN camera auto-play state across dashboard visits
- persist LAN camera auto-play state across dashboard visits
- thread feedback status emails under one conversation (#1565)
- add direct Cursor session and active branch links (#1572)
- unify ActivityPageShell, ArrivalFlowModal and GlassTooltip header (#1556)
- replace chat onboarding cards with WalkMe first-run flow and keep chat closed by default (#1325)
- replace chat onboarding cards with WalkMe first-run flow and keep chat closed by default (#1325)
- Hebrew Stage 1 plan prompt & clean Telegram card layout (#1482)
- add dual color-coded sprint progress bars in gtt with days, sprints and epic exclusion (#1563)
- add dual color-coded sprint progress bars in gtt (#1563)

### Bug Fixes
- hide broken img and show glass placeholder on snapshot error (#1530)
- settle SSO auth without waiting for clerkLoaded and fix E2E /api/user/me mock (#1577)
- use GlassInput prefix prop, guard nested Escape in drawer, and add screenshot zoom tests
- handle stateless covers, direct execution, and modal clipping (#1532)
- update arrival-flow & scenario-runtime mocks and mobile activity tap
- stabilize future automation hover, floating device icons, white bar & tooltip details (#1550)
- guard web-portal pairing code input with isEditable and timeout (#1354)

### UI / UX & Improvements
- remove cursor terminal icon and move compact card status to footer (#1572)

### Maintenance & DevOps
- save pending changes before merge
- fix unit tests across wizard, orb, modal, and feedback sync
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- save pending changes before merge
- auto update working tree
- save pending changes before merge
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- save pending changes before merge
- save pending changes before merge
- auto update working tree
- add new user and free-tier all-platforms flow with video and fix AddonHeader null name (#1354)
- auto update working tree

**Tickets:** #1325, #1354, #1482, #1530, #1532, #1550, #1556, #1563, #1565, #1572, #1577, #1585, #1587, #1591

## 1.10.28

_Released: 2026-12-10_

### Features
- Add dedicated 24h mobile activity graph with touch gestures and tap-to-inspect sheet
- dynamic Lego-style arrival/departure rules on HA-native scenarios and GlassScenarioCard (#1363)

### Bug Fixes
- restore tap-visible audio/enlarge and in-app large view (#1523)
- reset shared AudioContext in playReply test helper (#1533)
- play maestro orb audio via Web Audio API to prevent iOS lockscreen player (#1533)

### Maintenance & DevOps
- auto update working tree
- retrigger CI after flaky e2e connection refused (#1523)
- retrigger CI after cancelled PR workflow (#1523)
- cover tap chrome, enlarge contain, and stream rebind (#1523)
- save pending changes before merge
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree

**Tickets:** #1363, #1523, #1533

## 1.10.23

_Released: 2026-12-10_

### Features
- project future scheduled automations onto timeline (#1249)
- render filtered category icons on axis with subtle masked duration bars (#1252)
- add multi-category support, semantic icons and interactive category filters (#1252)

### Bug Fixes
- register LiveActivityPushTokenManager.swift with unique pbxproj IDs
- stabilize future automation hover, floating icons and tooltip details (#1249)

### Maintenance & DevOps
- save pending changes before merge
- auto update working tree
- auto update working tree
- save pending changes before merge

**Tickets:** #1249, #1252

## 1.10.21

_Released: 2026-12-10_

### Features
- force Cursor Cloud Agents to use auto model by default (#1540)
- enforce fail-closed timeline permissions and restricted UI state (#1251)
- add real-time foreground sync and APNs Live Activity push (#1526)
- open entity settings from media Live Activity tap (#1526)
- keep one pinned Telegram card per task (#1521)

### Bug Fixes
- wire live_activity_push socket types and fix apn.Provider test mock
- remove hyphens from outbound email copy (#1524, #1542)
- type TrackedActiveDeviceMedia.volumeLevel for Live Activity sync (#1526)
- show media Live Activity only while playing (#1526)
- publish commanded playback to media Live Activity (#1525)
- keep lock-screen play/pause glyph in sync (#1525)
- add the missing language request button (#1520)
- clarify the mobile feedback sheet (#1519, #1522)
- isolate Telegram notify sparse-checkout into .notify-checkout subdir

### Maintenance & DevOps
- lock IN_TESTING status i18n for brain settings (#1527, #1543)
- align resolveActivityVisibility fail-closed expectations to none (#1251)
- save pending changes before merge
- document playing-only media Live Activity and proof path (#1526)
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree

**Tickets:** #1251, #1519, #1520, #1521, #1522, #1524, #1525, #1526, #1527, #1540, #1542, #1543

## 1.10.10

_Released: 2026-12-09_

### Bug Fixes
- fix sparse-checkout cone mode and refresh iOS provisioning profiles

## 1.10.8

_Released: 2026-12-09_

### Features
- open dev->main PR on admin release and track CI in Telegram & Admin (Refs #1502) (#1502)
- unified AI details modal, Hebrew stage persistence, and enriched GitHub feedback issues (#1498)
- Cursor v1 Plan Mode, Stage 2 follow-up, Orkestra branches & live polling (Refs #1483) (#1483)
- show ticket proof clips on the card
- unify admin portal buttons to rounded square with transparent hover (#1459)
- add proactive suggestions UX, consent bridge, lifestyle insight card, 15 locales & WalkMe (#1469)
- add real-time behavior suggestion and insight dispatcher (#1468)
- add real-time behavior suggestion and insight dispatcher (#1468)
- open feedback modal from Maestro chat action and use cloud feedback pipeline (#1400)
- add personal routine and transition behavior profiler (#1466)
- add weekly behavioral baseline & lifestyle insights engine (#1467)
- Human State Model V2 with hybrid home/away, pre-sleep, meal lifecycle, hosting & hysteresis (#1464)
- add Proactive Suggestions V2 spec and behavioral SQLite schema (#1465)
- add pre-flight suggestion validation layer and SQLite anti-nagging (#1463)
- refine consent prompt triggers, banner layout, and test flags (#1462)
- add explicit automation-write consent flow and stop silent HA writes (#1462)
- unified FeedbackThread UI, IN_TESTING status & admin publicThread replies (#1460)
- add IN_TESTING status, clearer names & auto dev/prod sync (#1460)
- add read-only routine & human-state accuracy audit CLI (#1461)

### Bug Fixes
- compute next release version preview from actual dev package.json
- compute next release version preview from actual dev package.json
- remove backticks from PR_BODY in release.yml to prevent bash command substitution
- add Homebrew bin to PATH before gh CLI in release.yml
- ignore feature-branch CI runs in live release pipeline
- prefer Open Maestro dock button over header popover in openChat
- do not auto-open Maestro chat on first visit
- keep the Maestro dock session-only (#1495)
- keep the entrance tablet usable when devices fail to load (#1493)
- control lock-screen media off Wi-Fi (#1488, #1492)
- hide merge PR button once PR is merged (#1455)
- send owner reports through the LAN brain (#1481, #1484)
- isolate zone-scoped transition opportunities per zone
- scope local transition patterns by zone and session gaps
- count continuous activity heartbeats as single session opportunities
- narrow nullable DeviceEvent fields in transition profiler
- align dayType resolution with HouseMode REST_DAY/HOLIDAY (#1464)
- fallback on P2022 missing ignoreCount in inspect:routine (#1461)
- increase feedback payload limit, auto-compress screenshots, and align modal UI (#1453)

### UI / UX & Improvements
- unify all release & actions colors to primary and white opacity palette
- distinct status labels with primary/white opacity palette on LivePipelineCard
- use primary system color for release card success badge and progress bar

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- save pending changes before merge
- auto update working tree
- auto update working tree
- document local production SQLite snapshot path and safe usage
- sort mocked device events chronologically in zone isolation test
- save pending changes before merge
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- enforce single-quoted PR bodies for zsh safety
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree

**Tickets:** #1400, #1453, #1455, #1459, #1460, #1461, #1462, #1463, #1464, #1465, #1466, #1467, #1468, #1469, #1481, #1483, #1484, #1488, #1492, #1493, #1495, #1498, #1502

## 1.8.326

_Released: 2026-12-08_

### Features
- refine detail modal UX, sticky reply footer, unsaved guard, and visual proof (#1396)
- responsive mobile cards for internal pages and translucent nav drawer
- open, reply to, and delete requests in settings (#1396)
- add single live-updating Telegram release card and admin create release trigger (#1422)
- auto-run visual proof on PR open/update with skip-ci guard and issue title fallback (#1421)
- sync and trim before/after proof videos to post-hydration ready frame (#1421)
- support internal branch before/after videos and auto-playwright workflow (#1421)

### Bug Fixes
- keep Telegram captions valid when How to Test is long (#1397)
- include lock in dashboard-runtime DeviceType
- persist Home Assistant locks as type lock (#1392)
- send language requests through the HA Ingress API prefix (#1394)
- keep the hierarchy rail readable when it collapses (#1393)
- stop the settings page from flashing a loading banner (#1397)
- accept images in the settings report and attach client context (#1399)
- label environments Development/Staging/Production with primary styling (#1395)
- use Development label and primary pill styling across environments (#1395)
- name the development environment Development (#1395)
- use system accent on the system settings page (#1398)
- extract Vitest 5 workspace & live-reporter failed file paths for rt -F and auto-retry
- use absolute VISUAL_PROOF_OUT_DIR in pr-visual-proof workflow so BEFORE timing.json is preserved (#1421)
- open phone navigation in a drawer so pages use the full width (#1410)
- keep feedback tasks when deleting a linked GitHub issue (#1429)

### Maintenance & DevOps
- save pending changes before merge
- align agent workflow and branch conventions in .cursorrules
- auto update working tree
- save pending changes before merge
- auto update working tree
- mandate Playwright visual-proof spec for UI changes in llm-context workflow (#1421)

**Tickets:** #1392, #1393, #1394, #1395, #1396, #1397, #1398, #1399, #1410, #1421, #1422, #1429

## 1.8.318

_Released: 2026-12-08_

### Features
- fix media live activity sync, lock-screen controls, and layout (#1430)

### Bug Fixes
- allow Stage 2 retry from FAILED and persist Telegram live card (#1432)
- scroll older requests and open a searchable history (#1391)

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- auto update working tree

**Tickets:** #1391, #1430, #1432

## 1.8.315

_Released: 2026-12-08_

### Bug Fixes
- separate signing and provisioning profile for OrkestraLiveActivity
- harden two-stage AI feedback pipeline (dual-fire, auth, visual-proof, stage gates) (#1208)

**Tickets:** #1208

## 1.8.314

_Released: 2026-12-08_

- Maintenance and stability improvements.

## 1.8.313

_Released: 2026-12-08_

### Features
- add Cursor Cloud Agent Plan Mode for Stage 1 and Follow-up Build for Stage 2 (#1413)
- replace active devices text alerts with iOS Live Activity & Android chronometer (#1343)
- replace active devices text alerts with iOS Live Activity & Android chronometer (#1343)

### Bug Fixes
- verify Cursor webhook HMAC, sync PR open state, and auto-label visual-proof
- run brain-gateway prisma generate in pr-visual-proof workflow

### Maintenance & DevOps
- auto update working tree
- auto update working tree

**Tickets:** #1343, #1413

## 1.8.310

_Released: 2026-12-08_

### Bug Fixes
- add Retry Stage 2 & failure reason UI, fix Project #2 GraphQL user query, warn on skipped Cursor webhook (#2)
- ONVIF registry aliasing, WebRTC ICE/signaling hardening, and one-way audio controls (#1387)
- close P0-P2 gaps in automated feedback-to-resolution pipeline
- stop multipart MJPEG from freezing the dashboard (#1358)

### Maintenance & DevOps
- save pending changes before merge
- auto update working tree
- auto update working tree
- save pending changes before merge

**Tickets:** #2, #1358, #1387

## 1.8.306

_Released: 2026-12-07_

### Features
- polish UI, expand mobile/addon coverage, modular mocks & multi-locale support
- strict [y/N] duplicate ticket guard with warning banner (#1271)
- redesign release changelog view and parse markdown (#1186)
- redesign 2x2 lock toggle, live status, and device controls (#1371)
- redesign monochrome lock widget with full controls and battery (#1371)
- notify on remote device control while away with permissions & channel preferences (#1342)

### Bug Fixes
- replace em-dash with hyphen in visualHubScreen admin locale keys
- persist AI consent from local-addon and await sync before chat (#1373)
- suppress widget long-press menu on media volume +/- hold (#1372)
- remove remaining wall-clock flake in lan-cloud-failover and drop untracked validates file
- remove wall-clock timing flake in lan-cloud-failover spec
- proxy feedback via brain-gateway, stabilize fetchFn, and fix typecheck (#1370)
- route feedback to cloud-api and prefix local API paths under HA Ingress (#1370)
- prevent infinite QR re-fetch loop in GlobalInviteModalHost (#1374)

### Maintenance & DevOps
- auto update working tree
- capture wizard and mobile screenshots and update manifest
- save pending changes before merge
- auto update working tree
- auto update working tree
- save pending changes before merge
- auto update working tree

**Tickets:** #1186, #1271, #1342, #1370, #1371, #1372, #1373, #1374

## 1.8.297

_Released: 2026-12-07_

### Features
- add automated before/after video & screenshot proof pipeline (#1362)
- add automated before/after video & screenshot proof pipeline (#1362)
- add 3-stage arrival/departure modal, Maestro NLU, and web-portal E2E (#1275)
- end-to-end Home Arrival, Approaching & Departure flow UI, Maestro NLU, WalkMe, i18n & E2E (#1275)
- end-to-end Home Arrival, Approaching & Departure flow UI, Maestro NLU, WalkMe & E2E (#1275)
- wire Azure OpenAI & Hebrew detailed plan in Stage 1 planner (#1351)
- support Azure OpenAI & detailed Hebrew Stage 1 plan (#1351)
- add task & GitHub issue delete, live card services & fix Stage 1 workflow (#1351)
- remote task intake with images, live Telegram card & Cursor Stage 2 (#1351)

### Bug Fixes
- preserve hash route across transient connection errors in useAppBoot

### Maintenance & DevOps
- update activity guide line count and stabilize flaky parallel timeouts
- save pending changes before merge
- auto update working tree
- save pending changes before merge
- auto update working tree
- document required Paddle API key scopes and secretRef policy

**Tickets:** #1275, #1351, #1362

## 1.8.291

_Released: 2026-12-06_

### Features
- add explicit third-party AI data sharing consent modal & Privacy Policy update (#1330)
- switch & link badge icons + unified water heater modal (#1321)
- modular QuickActionEditor, capability-aware actions & shared Glass picker modals
- add unified camera detection pipeline and secure snapshot proxy (#1225)

### Bug Fixes
- preserve env fields via importOriginal in ha.connection.service-call.test
- skip REST fallback on HA service_validation_error and surface 4xx detail
- skip REST fallback on HA service_validation_error and surface 4xx detail
- target active devices widget and persist whats-new seen state
- harden iPadOS PCM capture and hide mic when Live voice is unavailable (#1329)
- remove Upgrade to Orkestra Premium copy and hide billing UI in HomeDetailsModal (#1332)
- add estimatedWatts to Entity model for typecheck (#1319)
- sync entity name/ID to HA, persist shutter inversion, fix sub-room mapping & dedupe room picker (#1319)
- route scenario list queries properly, localize draft titles, and wire editor action (#1221)
- align WidgetConfig entity action types, openEntityInfo options, and room title
- exclude gates from shutter macros, add entity tooltips and settings link
- deduplicate Maestro Aura voice messages and elevate capsule above sidebar

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- add 6.5-inch iPhone App Store screenshot preset (#1331)
- save pending changes before merge
- auto update working tree
- save pending changes before merge
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- save pending changes before merge
- auto update working tree
- align MaestroVoiceCapsule positioning expectations to 280px/72px
- auto update working tree
- align walkme-dashboard chrome hover test with #1199 (#1199)
- decompose occupancy.service.ts into modular units (#1048)
- decompose geminiLiveProxy into modular proxy units (#1052)
- decompose dashboardConfig.service.ts into modular units (#1049)

**Tickets:** #1048, #1049, #1052, #1199, #1221, #1225, #1319, #1321, #1329, #1330, #1331, #1332

## 1.8.274

_Released: 2026-12-05_

### Features
- automate ticket lifecycle, QA checklists, and validated gt new (#1298)
- add self-hosted autonomous dev agent daemon with pluggable LLM fallback and worktree rg/rt loops (#693)
- autonomous AI agent implementer engine with cursor-cli fallback and visual diff (#694)
- complete feedback intake, localized pill links, ticket focus & history persistence
- direct feedback, bug report & language request intake via Action-FSM
- auto-assign created issues to Project #2 sprint, send Telegram confirmation & add debug logs (#2, #1295)
- codebase-aware pre-issue AI triage via Azure/GitHub API, email+telegram digest, review loop & admin docs/dev-emails (#1295)
- split release and tasks telegram notification groups (#1291)
- showcase Maestro card & guided flip UX (#1218)
- add manual admin AI triage button and complete 15-locale i18n parity (#1208)
- add AI triage with Telegram quick-actions, Hebrew i18n and GlassTooltip in admin feedback (#1208)
- add two-stage AI feedback agent workflow, cloud sync and admin approval UI (#1208)
- 2-state activity visibility (all/own_only) and tailored tooltips (#1262)
- move Apps & Features (Home Activity) into permissions tree (#1262)
- trigger guides only on first open/add and add mobile settings guides (#1199)
- trigger guides only on first open/add and add mobile settings guides (#1199)
- track feedback & language hover hints under settings-hub (#1210)
- add feedback & language request guides, audio and E2E (#1210)
- add two-stage arriving & approaching home backend flow (#1069)
- add two-stage arriving and approaching home automation flow (#1069)
- default mobile search to all with inline active filter chip (#1202)
- localize feedback emails to 15 locales and add dark-mode safe email styling (#1206)
- add Figma screenshot capture pipeline and Admin Portal Visual Hub gallery (#458)
- configurable home activity visibility permissions (#1062)
- wire iOS Siri credential sync on login, home switch and logout (#805)
- add autonomous HA device discovery and onboarding agent (#452)

### Bug Fixes
- preserve @orkestra/ui-components exports in ChatPanel onboarding test mock
- ensure safe fallback labels for feedback confirmation chips
- use dir=auto for developer triage email digest
- prevent Active Devices widget overflow and neighbor overlap on web grid (#1215)
- allow mobile /app/settings/homes subpage and fix SettingsNav test mock (#1200)
- adapt settings pages for mobile and split user subpages (#1200)
- adapt settings shell and subpages for small and mobile screens (#1200)
- keep Home Planning route on click and reload without mutating server setupStage (#1246)
- include all actionable entity types and cameras in default search results (#1268)
- forward activityVisibility in putHomePermissionsMatrix (#1262)
- fix activity calendar visibility scope and web-portal exports (#1062)
- use SmartNetworkContext isLocal/connectionGeneration and add Maestro Siri alias (#805)

### UI / UX & Improvements
- allow 2-line wrap for Apps & System Features tree row (#1262)

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- auto update working tree
- save pending changes before merge
- decompose guest.service.ts into modular units (#1050)
- auto update working tree
- auto update working tree
- decompose billingSync.service.ts into modular units (#1051)
- save pending changes before merge
- auto update working tree
- auto update working tree
- update unique id/audioKey count assertions to 46 (#1210)
- update dashboardGuideScript line count to 46 (#1210)
- auto update working tree
- align architecture doc with backend-only #1069 scope (#1069)
- auto update working tree
- decompose areaView.ts into modular units (#1033)
- auto update working tree
- auto update working tree
- auto update working tree
- update featurePermissions expectation with default activityVisibility (#1062)
- save pending changes before merge

**Tickets:** #2, #452, #458, #693, #694, #805, #1033, #1050, #1051, #1062, #1069, #1199, #1200, #1202, #1206, #1208, #1210, #1215, #1218, #1246, #1262, #1268, #1291, #1295, #1298

## 1.8.246

_Released: 2026-12-05_

### Features
- add contextual gradual feature discovery engine (#881)
- dedicated gate widget design, gate icon & open-only mode (#1178)

### Bug Fixes
- exclude wall switch components from auto-widgets and automations (#1128)

### Maintenance & DevOps
- save pending changes before merge
- auto update working tree
- auto update working tree
- fix nested it in gateUtils.test and update guide hint count (#1128)
- add unified camera detection & maestro vision architecture spec
- auto update working tree
- split hierarchy entity mutations into focused hooks (#1026)
- decompose useHomeHierarchy into mappers and mutation hooks (#1026)
- decompose calibration.service.ts into modular units (#1046)

**Tickets:** #881, #1026, #1046, #1128, #1178

## 1.8.240

_Released: 2026-12-04_

### Features
- add language requests, multi-image feedback & admin triage
- add language request modal, authenticated feedback tracking, and admin triage (#447)
- add inline color-coded per-user permissions UI (#1103)
- add Shabbat and holiday behavior modes (#843)

### Bug Fixes
- sync isInverted in local-addon hierarchy & cover cache (#1182)
- add missing prisma migration for LocalMember, LocalUserEntityAccess, GateSchedule and extend migration guard

### Maintenance & DevOps
- decompose automation.tool.ts into modular units (#1043)
- decompose remote-tunnel.service.ts into modular units (#1045)
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- save pending changes before merge
- auto update working tree
- decompose ConfigGridPage.tsx into modular configGrid units (#1035)
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree

**Tickets:** #447, #843, #1035, #1043, #1045, #1103, #1182

## 1.8.232

_Released: 2026-12-04_

### Features
- add Android TV actionable overlays, camera PIP and remote quick bar (#851)
- proactive automation improvement engine with one-tap apply and rollback (#1071)
- add per-device live activity minimum duration threshold (#1063)
- mark setup-wizard completed in cloud preferences on home READY (#1120)
- context-aware voice-first Maestro pairing guide, spotlights & 15-locale audio (#1163)
- voice-first Maestro pairing guide, orb & spotlights across web and mobile (#1163)
- auto-detect inverted shutter direction from history (#1129)
- minimalist visual states, wall-squish morphing & baked mobile-safe chimes
- show bottom warning banner when gt opens or claims an In Progress ticket (#1174)
- add touch-safe contextual triggers and MobileGuideShell lifecycle (#1119)
- optimize Maestro Fast Voice latency, raw audio LLM fallback & edge-snap disconnect (#1066)

### Bug Fixes
- break circular import between scenario-pipeline.wiring and scenario-runtime
- add migration for guestDisconnectedAt and updatedAt defaults (#1170)
- use entity_id in getEntityCategory calls (#1071)
- export ScenarioImprovementDto, fix titleMap signature, and complete 15-locale i18n (#1071)
- filter broken entity replacements by taxonomy category and parent deviceType (#1071)
- require same room and type for broken entity replacement (#1071)
- fix titleMap return type annotation (#1071)
- improve GitHub Releases/Actions upstream error handling and diagnostics (#1166)
- avoid duplicate Maestro orb on unpaired home (#1163, refs #1184) (#1163, #1184)
- guard indexed elements in shutter-inversion detector
- use --from-config-datasource in Prisma 7 migrate diff check
- stabilize advanced-theming and walkme-mobile experimental specs
- tighten event ingest, add daily schedule miner, and fix semantic enrichment (#1064)
- add missing #1055 prisma migration, schema-sync guard & prod DB runbook (#1055)
- add mobile /audio proxy, phone-only hint filtering, and green tests (#1119)

### UI / UX & Improvements
- unify improvement banner and diff cards to bg-white/5 (#1071)

### Maintenance & DevOps
- save pending changes before merge
- auto update working tree
- auto update working tree
- decompose device-inventory.ts into modular units (#1047)
- auto update working tree
- decompose gateway.routes.ts into modular sub-routers (#1044)
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- add ShutterInversionSuggestion prisma migration (#1129)
- auto update working tree
- auto update working tree
- auto update working tree

**Tickets:** #851, #1044, #1047, #1055, #1063, #1064, #1066, #1071, #1119, #1120, #1129, #1163, #1166, #1170, #1174, #1184

## 1.8.213

_Released: 2026-12-03_

### Features
- add per-page Settings spotlight cues and smooth auto-scroll (#1161)
- add Settings Hub and per-tab contextual guides (#1137)
- add WalkMe coverage audit guardrail, reload/spotlight E2E assertions & docs sync (#1136)
- add WalkMe coverage audit guardrail, reload/spotlight E2E assertions & docs sync (#1136)
- add Living Home Activity tour row to MaestroGuidesCard (#1135)
- add Living Home Activity tour across tabs and drilldowns (#1135)
- add contextual hover explanations for all dashboard widget types (#1134)
- add contextual hover explanations for all dashboard widget types (#1134)
- polish unlimited guest icon badge, spinner, modal dedupe & webhook guard (Refs #1059) (#1059)
- polish unlimited guest badge, MemberEditModal toggle, webhook guard & tests (Refs #1059) (#1059)
- add Spaces structure tour and fix spotlight target measurement (#1133)
- map generic colors to 16 curated background presets across Maestro Fast-Path, Live, and Chat (#1054)
- global plural/neutral user addressing, masculine voice & Hebrew WalkMe home-page copy (#1131)
- complete 15-locale audio generator dry-run, unit parity & E2E coverage (#1077)
- add Settings Replay Hub and cloud walkthrough progress sync (#1076)
- add 3-layer interactive dashboard WalkMe tour (#1075)

### Bug Fixes
- restore Map generic type on pending state in AddConditionPickerModal
- populate req.localUser in resolveOptionalCallerRole for guest user-config (#1141)
- prevent useAppBoot openLocalLogin race during guest LAN handoff (#1141)
- render square full-width icon buttons in wizard icon picker grids
- handle nullable existing member in webhook guestExpiresAt (Refs #1059) (#1059)
- single voice session lock, mic/status telemetry & edge-snap dock disconnect (#1065)
- enforce single voice session lock, distinct orb states & edge-snap disconnect (#1065)
- LAN handoff 403 denied flow, direct join request, and tablet fingerprint persistence
- pass required onSwitchToText prop to MaestroVoiceCapsule

### UI / UX & Improvements
- decompose AddConditionPickerModal into modular units (#1042)
- decompose ConditionSection into modular units
- decompose ConditionSection into modular units

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- decompose DashboardApp into chrome, session hook and helpers (#1027)
- auto update working tree
- auto update working tree
- decompose CheckoutPage.tsx into modular units (#1032)
- decompose CheckoutPage.tsx into modular units (#1032)
- auto update working tree
- auto update working tree
- auto update working tree
- add 4 WalkMe E2E automation suites and document mandatory WalkMe coverage (#1140)
- auto update working tree
- clean debug logs and fix MaestroVoiceCapsule typecheck (#1075)
- auto update working tree

**Tickets:** #1027, #1032, #1042, #1054, #1059, #1065, #1075, #1076, #1077, #1131, #1133, #1134, #1135, #1136, #1137, #1140, #1141, #1161

## 1.8.191

_Released: 2026-12-02_

### Features
- display app version footer on login screens and env badge (#1070)
- advanced theming, background library, custom color picker & adaptive contrast (#1053)
- add WalkMe Task 4 interactive voice guide for wizard summary (#1114)
- add 5-step WalkMe voice and spotlight guide for wizard rooms stage (#1108)
- switch update icon to Rocket and add dev mock flag
- add one-tap and auto-update for HA add-on server (#1023)
- prefetch personalized TTS and polish post-pair spotlight sequence (#1074)
- unlimited guests, LAN-only remote blocking & per-user permissions backend (#1055)
- per-user permissions, unlimited guests & LAN-only remote blocking (#1055)
- add speaker Spotify support detection and dynamic local radio fallback (#1067)
- add GitHub Actions workflow runs tracking and visibility (#1024)
- wire Maestro interactive WalkMe guide into Setup Wizard (#1074)
- Clerk-compliant username sanitization, passwordEnabled guard & full Clerk backfill (#1005)
- clean-slate Maestro WalkMe foundation & mobile pairing migration (#880)
- tune bottom nav scroll compact animation to 2s linear with delay (#981)
- add smooth expand/collapse animations to nav sidebars and delayed scroll compacting to bottom nav (#981)

### Bug Fixes
- resolve cloud fallback offline errors, JSON leak, navigation & cloud preferences (#1019)
- pass onCheckedChange to GlassSwitch
- re-export AddonUpdateSection from package entrypoint
- clear auth spotlight on pair and only complete voice lines on play (#1074)
- declare MODIFY_AUDIO_SETTINGS in AndroidManifest for WebView mic capture
- prevent Turnstile duplicate render and handle missing requirements on /sso-callback (#1096)
- prevent Active Devices widget horizontal overflow on narrow mobile cells (#1022)
- type cur parameter in MaestroGuideProvider setRect updater
- type cur parameter in MaestroGuideProvider setRect updater
- add common.saving/saveChanges across 15 locales and enable jsdom in ProfileSettingsPage test (#977)
- complete missing settings.common save keys and add ProfileSettingsPage regression test (#977)
- include camera_stream in Add Widget picker and support localized widget type search
- stretch calibration wizard room and category rows to full width (#1010)
- open unified Glass modal for advanced lighting (#869)
- resolve review findings, scrim token, mobile routing & tests (#880)
- add required Room.zoneId and SettingsTabDef.descriptionKey in nav tests (#981)
- apply smooth width/padding transition to HierarchySidebar aside (#981)
- add jsdom env to nav tests and apply smooth rail transitions (#981)

### UI / UX & Improvements
- decompose AddTriggerPickerModal into modular units (#1040)
- show DEV instead of LOCAL in EnvironmentCornerBadge (#1070)
- decompose useHierarchyWorkspace into modular workspace units (#1037)

### Maintenance & DevOps
- decompose ChatMessageRow.tsx into modular chat/row units (#1039)
- auto update working tree
- auto update working tree
- save pending changes before merge
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- clean up duplicate divider in secrets-and-tokens doc (#1014)
- add persistent Azure CLI Service Principal auth helper (#1014)
- remove temporary debug logs from summary walkme (#1114)
- auto update working tree
- auto update working tree
- decompose types/home.ts into modular units (Refs #1029) (#1029)
- auto update working tree
- remove temporary cloud chat debug log (#1019)
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- mock i18n in SsoCallback test
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- decompose grouping.ts into modular units (#1036)
- decompose grouping.ts into modular units (#1036)
- decompose and remove legacy classifiers (#1028)
- remove duplicate test block in entityStateSemantics.test.ts (#1038)
- decompose entityStateSemantics.ts into modular semantics units (#1038)
- decompose gridLayout.ts into modular units (#1034)
- fix DeviceType fixtures in grouping.test.ts
- decompose grouping.ts into modular units (#1030)
- extract transport, dedup, and relay guard modules from SmartNetworkClient (#889)
- auto update working tree
- save pending changes before merge
- auto update working tree
- auto update working tree
- auto update working tree
- decompose HomeLocationSection into modular location units (#1031)
- decompose TriggerSection and ActivityJourneyGraph (#890)
- save pending changes before merge
- auto update working tree
- save pending changes before merge
- save pending changes before merge
- save pending changes before merge
- auto update working tree

**Tickets:** #869, #880, #889, #890, #977, #981, #1005, #1010, #1014, #1019, #1022, #1023, #1024, #1028, #1029, #1030, #1031, #1034, #1036, #1037, #1038, #1039, #1040, #1053, #1055, #1067, #1070, #1074, #1096, #1108, #1114

## 1.8.155

_Released: 2026-12-01_

### Features
- fallback Maestro chat to cloud when Local Brain is offline (#949)
- add Discovery gate type, 15-locale i18n & GateAdapter close key (#852, #1008)

### Bug Fixes
- select valid User fields and pass undefined to resolveChatModel
- dispatch Home Connect active_program on Play, Chat & Live (#998)

### Maintenance & DevOps
- auto update working tree

**Tickets:** #852, #949, #998, #1008

## 1.8.152

_Released: 2026-12-01_

### Features
- polish collapsed hierarchy rail alignment, glow pill and test types (#970)
- unify collapsible area tree rail with settings nav (#970)
- unify collapsible area tree rail with settings nav (#970)

### Bug Fixes
- omit Origin header on pk_live_ native Clerk FAPI requests

### Maintenance & DevOps
- auto update working tree
- prevent Docker Buildx builder container leaks on self-hosted runners (#1001)
- auto update working tree

**Tickets:** #970, #1001

## 1.8.149

_Released: 2026-12-01_

### Features
- native mobile Google OAuth ticket exchange & username sign-in parity (#966)
- split ceiling fan and integrated light into separate widgets with native modals (#974)
- unify subpages layout and move notifications under system (#988)
- redesign Active Devices widget for compact/narrow spaces (#950)

### Bug Fixes
- pass actingUser on reset relay and clear local deltas (#997)
- fallback to MediaRecorder on Android not-allowed and localize mic permission notice
- open native entity modal from RoomFanWidget and fix test prop types (#974)
- audit and complete missing Hebrew and 15-locale translations across Settings and app pages (#987)
- widen onService return type for DispatchService compatibility (#979)
- auto-close detail modal after starting cleaning (#979)
- update broken Release Center URL to admin.orkestra-assistant.com (#973)
- align swipe-back gesture direction with RTL/LTR layout

### Maintenance & DevOps
- document native Google OAuth setup, clients matrix, and prod verification
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- optimize Vitest CPU & RAM usage without reducing coverage (#933)
- optimize Vitest CPU & RAM usage without reducing coverage (#933)
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- add jsdom environment and cleanup in VacuumDetailModal test (#979)
- auto update working tree
- auto update working tree

**Tickets:** #933, #950, #966, #973, #974, #979, #987, #988, #997

## 1.8.138

_Released: 2026-12-01_

### Bug Fixes
- align RTL/LTR swipe-back direction in settings subpages (#955)
- add back button header to Notifications & Preferences settings subpage (#955)
- bind ClimateWidget details modal to widget entity and ignore disabled fallback thermostats (#936)
- stop thinking melody reliably on iOS read-only volume (#982)

**Tickets:** #936, #955, #982

## 1.8.135

_Released: 2026-11-30_

### Bug Fixes
- share unlocked AudioContext for iOS VAD and prevent unlockReplyAudio race (#953)
- fix Maestro Orb iOS audio/mic and bundle brain-gateway audio assets (#953)

### Maintenance & DevOps
- resolve fsm-audio asset paths relative to test file (#953)
- auto update working tree

**Tickets:** #953

## 1.8.134

_Released: 2026-11-30_

### Features
- redesign sign-in and sign-up pages with unified glass UI (#898)
- add real-time search bar to Home Layout & Entities page (#854)

### Bug Fixes
- map search groups to PanelGroup, soften search focus border, and fix search test (#854)
- lock mobile chat RTL width and restore horizontal page swipe (#954)
- lock mobile chat RTL width and restore horizontal page swipe (#954)
- abort server-side LLM and tool execution on request cancel
- fix optimistic guest disconnect state and add spinner to ActiveGuestCardView (#906)
- show SignOutConfirmModal with spinner from TopBar avatar menus (#906)
- add loading spinner and optimize logout/disconnect response (#906)
- restore chat index exports and fix MaestroOrbHost JSX wrapper
- unify Android floating bubble with Maestro orb, add in-place voice/text capsule, fix crashes & deduplicate in-app orb
- prevent bubble footer overflow caused by unconditional GlassTooltip wrapper (#945)
- stop checkout retry loop and exit skeleton on Paddle 403 error

### Maintenance & DevOps
- auto update working tree
- configure jsdom and ResizeObserver stub for HierarchyBrowser search test (#854)
- fix GlassTooltip unit test regressions and stabilize time-format E2E (#959)
- stabilize CheckoutPage error test mocks and jsdom env
- mock publishClockHourCycle in CheckoutPage error test

**Tickets:** #854, #898, #906, #945, #954, #959

## 1.8.125

_Released: 2026-11-30_

### Features
- replace native HTML title tooltips with unified GlassTooltip (#897)
- replace native HTML title tooltips with unified GlassTooltip (#897)

### Bug Fixes
- remove 'Siri' from AskMaestroIntent description to satisfy ITMS-90626
- prevent GlassTooltip narrow wrapping near viewport edge and remove unused capsJoined (#897)

### Maintenance & DevOps
- upload signed AAB artifact and support draft release status

**Tickets:** #897

## 1.8.122

_Released: 2026-11-30_

### Features
- organic gooey gum peel-off bridge with 100px detach threshold (#921)
- wake-up pop-out, sticky peel-off drag, idle zzz sleep, listening chime & reliable close (#921)
- redesign Room Summary Management modal (#899)
- delivery status checkmarks, live progress, cancel & retry (#902)
- refine message checkmarks, typing dots, live tool progress, retry and cancel (#902)
- improve layout and responsiveness of Profile, Homes & Users cards (#920)
- filter auxiliary sub-entities and enforce physical-device deduplication (#841)
- add anomaly alerts, monthly/yearly summaries and notification category integration (#835)
- add anomaly alerts, monthly/yearly summaries and mute toggle (#835)
- add anomaly alerts, monthly/yearly summaries and mute toggle (#835)
- unify all transactional email templates to white/gold layout (#907)

### Bug Fixes
- remove unused orbX variable in OrbEdgeEffects (#921)
- always run iOS and Android deploys on main releases
- fix iOS AppIntents build errors and migrate Android Play upload track to tracks
- stabilize Vitest/E2E experimental suites and resolve rt auto-retry hang

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- remove stray file and unused GeneralSettings import (#835)
- auto update working tree
- auto update working tree
- split ui-builder/ui-pages.ts by page domain (#888)
- modularize commandOrchestrator into focused modules (#887)
- split billingController and lib/paddle into domain modules (#886)

**Tickets:** #835, #841, #886, #887, #888, #899, #902, #907, #920, #921

## 1.8.109

_Released: 2026-11-29_

### Features
- add dedicated Notifications & User Preferences page with per-screen Maestro aura and native OS bridges (#879)
- deduplicate multi-stream cameras and support water_heater_switch/heater_switch (#849)
- per-device active state eligibility and transient cover metering (#849)

### Bug Fixes
- gate join request and approval emails by user notification preferences (#879)
- re-export NotificationsPreferencesPage from root index.ts (#879)
- allow dragging Quick Shortcuts glass container in edit mode (#868)

### Maintenance & DevOps
- update expected channelIds and guest nav tabs (#879)
- align push channels, guest settings nav, and joinNotificationsPush mocks (#879)
- guard ga on dev/main, add pre-merge dirty check in sm, and enhance nb branch flow
- fix strict null checks and i18n mock in #868 regression tests (#868)
- fix i18n mock and mouse drag target in #868 regression tests (#868)
- auto update working tree

**Tickets:** #849, #868, #879

## 1.8.106

_Released: 2026-11-29_

### Features
- auto-scroll and glow-highlight newly added widgets (#840)
- add join-home request and approval notifications across chat, push, and email (#641, #644)
- add intent-specific energy fast-path replies across 15 locales (#866)
- add 15-locale fast-path local matcher for energy queries (#866)
- deterministic fast-path nickname prompt & filter error turns from history (#682)
- use Maestro nickname in text greeting fast-path (#682)
- increase modal backdrop blur to 120px and unify remaining modals (#839)
- unify glass modal blur and translucent white/5 surfaces (#839)
- upgrade rg with parallel DAG execution, live footer, ETA & timing stats (#653)
- upgrade rg with parallel DAG execution, live footer, ETA & timing stats (#653)
- add device & entity rename modal with HA registry & entity_id sync
- redesign transactional emails with unified layout, brand logo and RTL polish (#775)
- vertical scroll room/zone navigation and long-press preview (#596)
- add sliding drag pill and smooth scroll to vertical sidebar (#628)
- minimal resting state while playing with hover/tap reveal (#786)
- redesign TopBar Maestro chat popover to match Glass Design System (#862)
- display entity capabilities as Glass pills in Entity Settings modal header (#823)
- auto-add home_header and active_devices widgets with one-time migration (#697)
- add energy consumption and read-only sensor query tools for Chat and Live Voice (#483)

### Bug Fixes
- load onnxruntime-web lazily from CDN to eliminate 28MiB WASM bundle bloat (#914)
- load onnxruntime-web lazily from CDN to eliminate 28MiB WASM bundle bloat (#914)
- mock ui-components in timeFormatStore test and persist timeFormat in E2E stub
- guard push dismiss plugin methods and prevent unhandled teardown rejections in CI
- disable TTS voice replies in regular text chat; keep active only in Maestro Aura (#896)
- stabilize vertical room navigation, two-stage peek, nav clipping and real-time pill sync
- remove unsupported rateLimit field from GraphQL mutations
- type HA registry update payloads with MessageBase type field
- use onCheckedChange on GlassSwitch and update RenameEntityModal test
- refine vertical page slide-in portal and gesture cleanup (#596)
- pin home_header top, append active_devices at bottom, and wire brain migration (#697)

### Maintenance & DevOps
- fix fake-timer deadlock in new widget highlight tests (#840)
- auto update working tree
- auto update working tree
- auto update working tree
- decompose ChatPanel.tsx into modular hooks & helpers (#885)
- auto update working tree
- auto update working tree
- polish terminal layout, alignment, parallel DAG runner & live failure streaming (#876)
- optimize GitHub Project #2 GraphQL usage with shared cache, 1-pt lookups & batched mutations (#2)
- update AddHomeModalView blur assertion to 120px (#839)
- add monorepo large-files audit, decomposition plan, and non-blocking size guardrail
- auto update working tree
- auto update working tree
- auto update working tree
- add defaultHomeWidgetsV1 flag and update mock in userDeltaSync test (#697)
- auto update working tree

**Tickets:** #2, #483, #596, #628, #641, #644, #653, #682, #697, #775, #786, #823, #839, #840, #862, #866, #876, #885, #896, #914

## 1.8.84

_Released: 2026-11-29_

### Features
- add fan_switch type, show entity context in type modal, fix i18n & GlassSwitch guard (#817)
- add fan_switch type, show entity context in type modal, fix i18n & GlassSwitch guard (#817)
- refine compact mobile bottom nav size and expand on page swipe (#584)
- compact mobile bottom nav capsule on scroll and idle (#584)
- render full rich ChatMessageRow elements in TopBar mini-chat popover (#846)
- add Activity page Energy Consumption view with charts and room/device breakdown (#834)
- add iOS Siri App Intents + bridge and Android floating orb overlay + settings toggle (#453)
- add iOS Siri App Intents and Android floating orb overlay + quick tile (#453)
- unify room occupancy with Wasp-in-a-Box and sticky human activity (#709)
- enable floating orb in wall kiosk mode and add HA Assist conversation agent (#808)
- add background sampler, regional tariff & dashboard widget (#833)
- polish TopBar search dropdown, portal blur, system-room filter & mini-chat options (#624)
- implement unified TopBar Glass Command Palette (Cmd+K) and direct Maestro dispatch (#624)
- add cultural/external holiday scopes, glass tooltips & 15-locale i18n (#757)
- display Shabbat, holidays, and holiday eves in monthly calendar (#757)
- phase 1 per-entity power metering, wattage estimation & entity settings field (#832)
- phase 1 per-entity power metering, wattage estimation & entity settings field (#832)
- sync live count store, 1x1 zigzag tiles, and gravity backfill (#813)
- overhaul AddWidgetModal to entity-first catalog and flexible widget footprints (#530)
- polish sun-like orb, relocate settings to System, and add multi-variant 15-locale audio (Refs #829) (#829)
- add hey_maestro ONNX model, fix wake-word & orb cleanup
- dynamic in-grid zigzag auto-sizing and display-only reflow (#813)
- complete Tier 0/1 ElevenLabs audio, mobile liveConfig, and on-device openWakeWord
- wire MediaRecorder VAD quick voice, chimes, auto-followup & Gemini Live orb (#807)
- add 64px gold-vortex Maestro Orb, flick edge-snap & 3-gesture capsule across all shells (#807, Refs #454) (#454, #807)
- add floating Gold-Fire Maestro Orb, edge-snap & 3-gesture capsule across all shells (#807, Refs #454) (#454, #807)

### Bug Fixes
- satisfy strict typecheck in useEnergySummary and energy-aggregator (#834)
- exclude boiler/appliance switches from switch action binding (#822)
- exclude boiler/appliance switches from switch action binding (#822)
- persist last snapshot locally and prevent broken startup state (#803)
- resolve TS2322, unused import, 2x1 test expectation, and docs (#813)

### UI / UX & Improvements
- split language-specific ignored terms in audit-i18n (#833)

### Maintenance & DevOps
- auto update working tree
- remove mini-chat debug log and fix AddonHeader composer types (#846)
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- document IGNORED_EXACT_STRINGS in tools/audit-i18n.py (#833)
- auto update working tree
- preserve #387 test alongside #803 startup resilience regression (#387, #803)
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree

**Tickets:** #387, #453, #454, #530, #584, #624, #709, #757, #803, #807, #808, #813, #817, #822, #829, #832, #833, #834, #846

## 1.8.70

_Released: 2026-11-27_

### Features
- add Admin Portal Release Center, Cloud API GitHub proxy, and live gr monitor (#688)
- polish mobile timeline layout, icon collision clustering & highlighted midnight axis (#756)
- refactor timeline range bounds, cross-midnight stitching & unified room connector highlight (#756)
- polish EntityQuickControlModal, add hierarchy cache, and render live widgets in room modals (#531 #529) (#529, #531)
- add EntityQuickControlModal and redesign room modals with GlassModal (#531 #529) (#529, #531)
- replace all native select elements with unified GlassSelect (#601)
- replace all native select elements with unified GlassSelect (#601)
- scope linking to switches, refine card/modal UX and room localization (#446)
- unified entity linking, unsaved dialog, and clean lint/typecheck
- add hierarchy target picker modal, role-aware 1-click suggestions, and sync mode tooltips
- add switch bindings engine, entity command coalescing queue, and inspector UI
- deduplicate sub-entities, domain icons, RTL truncation and role/user settings (#699)
- overhaul edit mode UX with minimal drag placeholders and container actions (#696)

### Bug Fixes
- add activeSpans to ActivityTimelineRoomItem (#688)
- allow vertical touch scroll in mobile edit mode (#696)

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- add Maestro Ubiquitous Voice architecture spec (#806)
- auto update working tree
- auto update working tree
- auto update working tree

**Tickets:** #446, #529, #531, #601, #688, #696, #699, #756, #806

## 1.8.62

_Released: 2026-11-26_

### Bug Fixes
- block turn-off on room entry, dedupe pushes, localize mined title (#798)
- handle Paddle 403 forbidden with backoff and concise logs

**Tickets:** #798

## 1.8.60

_Released: 2026-11-26_

### Features
- auto-generate changelog and sync to HA add-on store (#731)
- auto-generate changelog and sync to HA add-on store (#731)
- add extended human states, SNACKING/dwell hysteresis, mobile sleep telemetry, passive noise exclusion & StateEvent retention (#710)

### Bug Fixes
- support split English phrasal verbs and natural fallback copy in demo chat (#783)
- support split English phrasal verbs in demo chat (#783)
- prevent 1x1 widgets from stretching in 2-row containers (#440)
- sync AddHomeModal resolving state, handleGoToHome loading, cross-type backend guards and e2e spec
- join & roster follow-ups (admin chat scoping, guest dedupe, modal loading, avatar, auto-PRO)

### Maintenance & DevOps
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree
- auto update working tree

**Tickets:** #440, #710, #731, #783

## [v1.2.0] - 2026-09-02

- Initial release
