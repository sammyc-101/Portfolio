# Silver Palace – Performance Test Cases

## Test Suite Information

| Field | Details |
|---|---|
| Project ID | QA-002 |
| Date & Time| 12-28-2026 at 645PM MST|
| Test Suite ID | SP-QA-002 |
| Game Version | 1.0 |
| Platform | PC |
| Operating System | Windows 11 |
| Input | Keyboard and Mouse |
| Target Frame Rate | 60 FPS |
| Tester | Sammy Cardinal |

---

## SP-QA-002 – 

**Objective:**

Verify that the main menu displays correctly after launching Silver Palace and that its primary interface elements and navigation options function as intended.


**Preconditions:**

- Silver Palace is installed and launches successfully.
- The player has access to the title screen and login/start menu.
- Keyboard and mouse are connected and functioning.
- The game is running on the documented testing environment.

**Test Steps:**

1. Launch Silver Palace.
2. Wait for the title screen to appear.
3. Observe the main menu interface.
4. Verify that the displayed menu elements are visible and properly positioned.
5. Check that menu text, icons, and buttons are readable.
6. Move the mouse over the available menu buttons.
7. Select the "Start" button.
8. Observe whether the game responds and transitions to the login/start screen.

**Expected Result:**

- The title screen loads successfully.
- Main menu elements display without missing graphics or visual errors.
- Text and buttons are readable and properly aligned.
- Menu buttons respond to mouse interaction.
- Selecting "Start" transitions the player to the appropriate login/start screen.
- No crashes, freezes, or unexpected visual issues occur.

**Actual Result:**

- Pressing and holding the menu toggle key successfully expanded the collapsed menu bar.
- Hovering over menu options successfully triggered their visual highlight states.
- Clicking a menu option successfully opened the corresponding menu.
- Pressing the default ESC key bind successfully opened the menu.
- Mouse movement and interaction functioned successfully.
- Displayed menu options were visible and properly positioned.
- Menu text, icons, and buttons were readable.
- The loading sequence before reaching the login screen appeared to take longer than the subsequent artwork loading screen. This differed from the loading behavior observed in SP-QA-001.

**Status:**

Pass – Gameplay loaded successfully.

**Performance Assessment:**

Menu interaction and navigation responded successfully during testing.

A difference in loading behavior was observed compared to SP-QA-001. The loading stage preceding the login screen appeared to take longer than the subsequent artwork loading screen.

Exact durations were not recorded for these individual loading stages. Additional timed testing is recommended to establish a consistent performance baseline.

**Evidence:**

Pending screenshot or screen recording.

---

## Performance Test Execution Summary

| Test ID | Test Name | Observed Result | Status |
|---|---|---|---|
| SP-QA-002 | Main Menu Display and Navigation | Menu expanded and opened successfully using keyboard and mouse. Hover highlights, menu visibility, positioning, and readability functioned as expected. Loading-stage timing differed from the previous test; exact durations not recorded. | Pass |

## Tester Notes

N/A
