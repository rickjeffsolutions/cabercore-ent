# CaberCore Judging Protocol
## Highland Athletics — Official Event Documentation
### v2.3.1 (probably, check the changelog, I don't remember what we incremented last)

---

> **NOTE:** This document is the canonical source of truth for how CaberCore scores events. If something in the app contradicts this doc, the doc is right and the app has a bug. File it. Alasdair has been ignoring JIRA-4417 since February and I'm tired of explaining this in Slack.

---

## Preamble

This protocol governs judging behavior and data entry for all nine standard Highland Athletics events as implemented in CaberCore. Head judges are responsible for ensuring their team uses the tablet interface, not the backup clipboard sheets Brigid printed "just in case." The backup sheets cause double-entry errors. We spent three weekends fixing the Inverness data because of those sheets.

CaberCore records all throws in imperial units internally and converts on display. Do not ask why. See `#CR-2291` for the full argument. We landed on imperial. It's done.

---

## Section 1: The Nine Events

### 1.1 Braemar Stone

A standing put — no run-up allowed. The stone rests against the neck/chin at the start. Judge watches for foot fault on the toeboard.

**Foot fault:** Any part of the foot crossing the front edge of the toeboard before the stone is released. Call it clearly. Enter `FOUL` in the throw result field. Do not enter a distance for a foul throw.

Typical stone weight: 20–26 lb (men), 13–18 lb (women). Weights vary by games, verify in the Event Setup screen before competition starts. Tormod keeps forgetting to set this and then we get calls at 11pm.

Scoring: best of three valid attempts. System handles ties by fallback to second-best distance. If that's also tied, third. If *all three* are identical I genuinely don't know how that happens physically but the tiebreak goes to the competitor with the fewest fouls in the session. See `resolvers/stone_tiebreak.go` line 84.

---

### 1.2 Open Stone

Same as Braemar but a run-up (glide or spin technique) is permitted. The toe-board rule still applies at release. Judges: pay attention, the spin athletes release later and your instinct will be wrong about where the fault line is. Stand to the side, not behind.

Weight range similar to Braemar. Same scoring logic.

---

### 1.3 Heavy Hammer

Weight: 22 lb (men), 16 lb (women). Hammer must be thrown from a static position — feet cannot move once athlete is set. Handle can be wood or rattan, ball is metal.

Distance measured from the inside of the toeboard to the nearest mark in the ground. If it lands in the crowd because someone left the rope barrier down again, that's a separate incident report. CaberCore has an incident field, use it. Mícheál added that field in v2.1 specifically because of Oban 2024 and I will not elaborate.

---

### 1.4 Light Hammer

Same rules as Heavy Hammer. Weight: 16 lb (men), 12 lb (women).

Both hammers are judged by the same judge when possible. Enter throws in the correct event tab. This seems obvious and yet.

---

### 1.5 Light Weight for Distance (LWD)

28 lb weight with a chain/handle, one hand only. Athlete may spin. Release before the toeboard. Distance measured from the inside edge of the board to the nearest point of landing.

The weight must stay connected — if the chain comes loose and the ball flies separately, call a foul and file a safety report immediately. The `EQUIPMENT_FAILURE` flag in CaberCore will notify the equipment marshal. This actually works, unlike the SMS alerts which Alasdair still hasn't fixed since the Twilio migration.

---

### 1.6 Heavy Weight for Distance (HWD)

56 lb. Same rules as LWD, different weight class tab. Do not mix them up in data entry. The system *will* let you enter a 56 lb throw under LWD. It will look fine. It will destroy the leaderboard. Ask me how I know.

// TODO: add a server-side guard for this before Portree — Brigid mentioned it in standup, CR-2388

---

### 1.7 Weight Over Bar (WOB)

Athlete throws the 56 lb weight (one-handed) over a horizontal bar. Heights start at a set opening height and increment. Three attempts per height. Pass on a height is allowed but you cannot come back down.

Judge signals: arms raised = clear, arms crossed = knock (fault). Enter `CLEAR` or `KNOCK`. If the athlete's body touches the bar but the weight clears... honestly check with the head judge, this comes up more than you'd think and the ruleset is ambiguous. I have a comment in `#general` from March that went unanswered. Filed as JIRA-4502, also ignored.

Bar heights entered in CaberCore in inches. The display converts to feet+inches automatically. If it shows something insane like 14'7" then someone entered 175 instead of 175 and the conversion is still correct, the height is just wrong. Blame the person entering heights, not the app.

---

### 1.8 Sheaf Toss

A bundle of straw (or bag, at most games) thrown over a bar using a pitchfork. Three tines maximum on the fork. Two-handed throw. Same height-increment scoring as WOB.

Weight: 16 lb (men), 10 lb (women) — verify at setup, some games run lighter.

Note: CaberCore tracks sheaf weight per event because it varies more than any other implement and we kept getting wrong results at smaller games that BYOB (bring your own bundle). The weight field is mandatory. If a judge tries to submit without it, the form will not submit. This is intentional. Tormod called this "aggressive UX." I called it "correct."

---

### 1.9 Caber Toss

Die Königsdisziplin. The big one. The reason CaberCore exists.

The caber is judged not by distance but by **clock position**. A perfect toss is 12:00 — the caber falls directly away from the athlete, small end pointing straight forward. Judging is angular.

Scoring scale:

| Result | Description |
|--------|-------------|
| 12:00 | Perfect. Rare. Buy that athlete a drink. |
| 11:xx / 12:xx | Very good. Record to nearest minute. |
| 9:00 / 3:00 | Caber fell perpendicular. Still a turn. |
| No turn | Caber did not fully rotate. Score = degrees of rotation at best attempt, e.g. "45°" — enter as angle, not clock time |

The judge stands behind and to the side. They call the clock time. One judge per toss, second judge on standby if there's a dispute. Enter the clock position as `HH:MM` in the throw field — the system parses this. If you type "twelve o'clock" it will not parse this. I should add better error messaging. // TODO before next season pls

Caber dimensions vary by games. Weight and length should be entered in Event Setup. If the caber breaks during competition — and it happens, it happened at Braemar in front of everyone — you document the incident, the head judge rules on whether attempts before the break count, and you continue with a replacement if available. CaberCore has no special handling for mid-competition caber replacement. Add it to the backlog. JIRA-4601, I just made that up but someone should create it.

---

## Section 2: Distance Measurement Rules

All distance events (stones, hammers, weights for distance) follow the same measurement protocol:

1. **Measurement point:** From the *inside* edge of the toeboard (closest edge to the athlete) to the *nearest* landing mark in the ground. Not the deepest mark. The nearest point where the implement first contacted the ground.

2. **Implement must be in bounds:** A throw that lands outside the designated throwing sector is a foul regardless of distance. Sector boundaries should be marked with flags or tape before competition. CaberCore does not track sector boundaries — that's a physical setup thing, not a software thing. Fermín asked about this. The answer is no.

3. **Measurement tools:** Steel tape only for official record throws. Fiberglass tape is acceptable for preliminary rounds. Enter distance in feet and inches as decimal feet in CaberCore (e.g. 42 feet 6 inches = 42.5). The conversion helper is in the sidebar. Use it.

4. **Disputed measurements:** Re-measure immediately, before the next throw. Once the next athlete throws, the measurement stands. Log the dispute with the `MEASUREMENT_DISPUTE` flag even if resolved. We need that data for judge calibration reports.

5. **World record throws:** If a throw exceeds the listed world record by more than 10%, CaberCore will flag it for manual review before publishing to the leaderboard. This is not an accusation of cheating. This is a "someone probably entered the wrong unit" guard. The threshold was calibrated against actual records as of 2025 Q1. See `constants/world_records.go`.

6. **Foul throws:** Always entered, always counted against the attempt count, never assigned a distance value. A foul counts as an attempt. You cannot "take it back." The app will not let you delete a throw, only mark it as foul. This is on purpose. 심판은 기억한다.

---

## Section 3: Re-Toss Requests

### What to do if an athlete demands a re-toss

Do not engage.

---

## Appendix A: Judge Certification Levels

CaberCore supports three judge credential tiers (Provisional, Certified, Master) which affect which events they can be assigned to as head judge. See `admin/judge_roster.go` for how this maps to UI permissions.

Certification data is not managed in CaberCore — it pulls from the federation API on login. If a judge's cert isn't showing correctly, the problem is upstream. We cannot fix it on our end. Direct them to the federation portal. Yes, I know the federation portal is bad. We all know.

---

## Appendix B: Known Edge Cases

- **Simultaneous fouls:** If athlete commits both a foot fault AND the implement lands out of bounds, record both flags. The throw is still one foul attempt.
- **Wind holds:** CaberCore has a `HOLD` status for throws delayed due to wind or safety reasons. A hold does not consume an attempt. The clock stops. Use it correctly.
- **DNF / DNS / Withdrawal:** Use the status dropdown. Do not leave a competitor with 0 throws and no status — this looks like a data entry error and Brigid will email me about it.
- **Animals on the field:** The `INCIDENT` field is freeform text. Use your judgment.

---

*Last updated: some night in late June, before Portree prep began. If you find errors, Slack me or open a doc PR, I'll merge it eventually.*

*— Séan*