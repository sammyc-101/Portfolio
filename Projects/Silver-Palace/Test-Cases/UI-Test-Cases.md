
# Silver Palace – Performance Test Cases

## Test Suite Information

| Field | Details |
|---|---|
| Project ID | QA-001 |
| Date & Time| 12-28-2026 at 645PM MST|
| Test Suite ID | SP-QA-001 |
| Game Version | 1.0 |
| Platform | PC |
| Operating System | Windows 11 |
| Input | Keyboard and Mouse |
| Target Frame Rate | 60 FPS |
| Tester | Sammy Cardinal |

---

## SP-QA-001 – Login-to-Gameplay Loading Time

**Objective:** Measure the time required for the game to transition from the login/start screen into the previously saved gameplay location.

**Preconditions:**
- Game has launched successfully.
- Title screen and login/start screen are accessible.
- Existing game progress is available.

**Test Steps:**
1. Launch Silver Palace.
2. Wait for the title screen to appear.
3. Select the "Start" button.
4. Allow the login/start screen to load.
5. Begin timing from the fully loaded login/start screen.
6. Observe the subsequent artwork loading screen.
7. Record the loading percentage displayed when the loading screen first appears.
8. Stop timing once gameplay resumes at the previously saved location.

**Expected Result:**
- The game transitions from the login/start screen into gameplay.
- The loading process completes without crashing or freezing.
- The player returns to the previously saved game location.

**Actual Result:**
- Title screen appeared within approximately 20 seconds of launching the game.
- After selecting "Start", the login/start screen loaded.
- The subsequent artwork loading screen initially displayed 65%.
- Transition from the fully loaded login/start screen to active gameplay took approximately 48 seconds.
- Gameplay loaded successfully at the previously saved location.

**Observed Loading Time:** Approximately 48 seconds.

**Initial Loading Percentage:** 65%.

**Status:** Pass – Gameplay loaded successfully.

**Performance Assessment:** Loading time recorded for baseline comparison. No developer-defined loading-time requirement is currently available, so the 48-second duration is not independently classified as a performance defect.

**Evidence:** Screenshot or recording pending.

---

## Performance Test Execution Summary

| Test ID | Test Name | Observed Result | Status |
|---|---|---|---|
| SP-QA-001 | Login-to-Gameplay Loading Time | Approximately 48 seconds; initial loading display at 65% | Pass |

## Tester Notes

Loading time should be measured consistently in future tests.

Additional observations may include loading times after restarting the game, returning from other areas, or entering gameplay after subsequent sessions.

Results should be compared using the same game version and testing environment where possible.
