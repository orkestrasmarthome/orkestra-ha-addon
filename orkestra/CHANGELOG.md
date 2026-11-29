# Changelog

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
