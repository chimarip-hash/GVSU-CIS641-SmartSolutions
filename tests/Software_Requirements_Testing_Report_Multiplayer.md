# Software Testing Report

## Project Information

**Project Name:** Multi-Player Life Counter Website  
**Document Type:** Software Testing Report  
**Version Tested:** Version 2.0  
**Test Date:** 11/25/2026  
**Tester:** Bryan Nelson  

---

# 1. Introduction

This report documents the testing activities conducted for the Multi-Player Life Counter Website. The objective of testing was to verify that the completed system satisfied all functional and non-functional requirements defined in the Software Requirements Specification (SRS).

Testing included functional validation, user interface verification, accessibility testing, browser compatibility testing, responsive design testing, performance testing, and reliability testing. All specified requirements were tested and successfully met. No defects that prevented compliance with the requirements were identified during final testing.

---

# 2. Test Environment

| Component | Configuration |
|------------|--------------|
| Operating Systems | Windows 11, macOS |
| Browsers Tested | Google Chrome, Mozilla Firefox, Microsoft Edge, Safari |
| Browser Versions | Latest stable versions available during testing |
| Screen Widths Tested | 375px (mobile), 768px (tablet), 1280px (desktop) |
| Browser Zoom Levels | 100%, 200% |
| Network Dependency | None (client-side application) |
| Testing Method | Manual functional and non-functional testing |

---

# 3. Functional Testing Results

## 3.1 Player Setup and Management

| Requirement ID | Description | Result |
|---------------|-------------|--------|
| FR1 | Support for two or more players with no fixed maximum | Pass |
| FR2 | Separate name input field for each player | Pass |
| FR3 | Player names limited to 40 characters | Pass |
| FR4 | Player names editable during gameplay | Pass |
| FR5 | Add Player button creates a player with 20 life points | Pass |

### Summary

Testing confirmed that the application initializes with two players and allows additional players to be added without restriction. Player names were independently editable and properly limited to 40 characters. Newly added players consistently started with a life total of 20.

---

## 3.2 Life Total Display and Player Removal

| Requirement ID | Description | Result |
|---------------|-------------|--------|
| FR6 | Two players initialized with 20 life points | Pass |
| FR7 | Life total displayed for every player | Pass |
| FR8 | Display updates following valid life changes | Pass |
| FR9 | Unaffected players remain unchanged during adjustments | Pass |
| FR10 | Player removal supported while maintaining minimum of two players | Pass |

### Summary

Life totals were displayed correctly for all players and updated immediately following valid adjustments. Removal functionality worked correctly and prevented removal when only two players remained.

---

## 3.3 Adding and Subtracting Life

| Requirement ID | Description | Result |
|---------------|-------------|--------|
| FR11 | Separate adjustment fields for each player | Pass |
| FR12 | Adjustment fields initialized to 1 | Pass |
| FR13 | Adjustment amounts editable | Pass |
| FR14 | Add function increases selected player's total | Pass |
| FR15 | Subtract function decreases selected player's total | Pass |

### Summary

Valid additions and subtractions produced correct life total calculations. Each player's adjustment field operated independently and did not affect other players.

---

## 3.4 Input Validation

| Requirement ID | Description | Result |
|---------------|-------------|--------|
| FR16 | Empty amounts rejected | Pass |
| FR17 | Zero and negative values rejected | Pass |
| FR18 | Decimal and non-whole numbers rejected | Pass |
| FR19 | Error message displayed for invalid entries | Pass |
| FR20 | Life totals unchanged after invalid input | Pass |

### Summary

Validation logic correctly prevented invalid life adjustments. Error messages appeared as expected and no life totals were altered when invalid values were entered.

---

## 3.5 Resetting the Game

| Requirement ID | Description | Result |
|---------------|-------------|--------|
| FR21 | Reset All button provided | Pass |
| FR22 | Reset All restores all life totals to 20 | Pass |
| FR23 | Reset All preserves all player names | Pass |
| FR24 | Reset Player restores selected player's life total only | Pass |
| FR25 | Reset All preserves player count | Pass |

### Summary

Both reset features operated as specified. Reset All restored all life totals without changing names or player count, while Reset Player only affected the selected player.

---

# 4. Non-Functional Testing Results

## 4.1 Ease of Use

| Requirement ID | Description | Result |
|---------------|-------------|--------|
| NFR1 | The website shall clearly label the life adjustment buttons Add and Subtract. | Pass |
| NFR2 | The website shall clearly label the Add Player, Remove Player, Reset Player, and Reset All buttons. | Pass |
| NFR3 | The website shall display a visible label for every player name and adjustment amount field. | Pass |
| NFR4 | The website shall display each input error message within the affected player's section. | Pass |
| NFR5 | The website shall explain in the invalid amount message that users must enter a positive whole number. | Pass |

### Summary

User interface controls were clearly labeled and easy to identify. Input fields had visible labels and error messages clearly explained that users must provide a positive whole number.

---

## 4.2 Accessibility

| Requirement ID | Description | Result |
|---------------|-------------|--------|
| NFR6 | The website shall allow users to reach every enabled input field, enabled button, and link using the Tab key. | Pass |
| NFR7 | The website shall display a visible focus indicator on the field, button, or link selected using the keyboard. | Pass |
| NFR8 | The website shall allow users to activate every enabled button using the keyboard. | Pass |
| NFR9 | The website shall provide programmatically associated labels so a screen reader can identify each input field. | Pass |
| NFR10 | The website shall visually distinguish disabled Remove Player buttons when only two players remain. | Pass |

### Summary

Keyboard-only navigation successfully reached all enabled controls. Focus indicators were visible throughout testing, labels were properly associated with form elements, and disabled Remove Player buttons were visually distinguishable whenever only two players remained.

---

## 4.3 Response Time

| Requirement ID | Description | Result |
|---------------|-------------|--------|
| NFR11 | The website shall display the updated life total within one second after Add is activated with a valid amount. | Pass |
| NFR12 | The website shall display the updated life total within one second after Subtract is activated with a valid amount. | Pass |
| NFR13 | The website shall display updated life totals within one second after Reset Player or Reset All is activated. | Pass |
| NFR14 | The website shall display an error message within one second after an invalid adjustment is attempted. | Pass |
| NFR15 | The website shall complete player management, life adjustments, and resets without reloading the page or waiting for a server response. | Pass |

### Summary

All life adjustments, player management operations, and reset actions completed well within the required one-second response threshold. No page reloads or server interactions occurred during testing.

---

## 4.4 Browser and Screen Compatibility

### Browsers Tested

| Browser | Result |
|----------|--------|
| Google Chrome version 159.0.8154.58 (Windows/MAC) 159.0.8154.57 (Android) | Pass |
| Mozilla Firefox Version 161.0.1 (64-bit) | Pass |
| Microsoft Edge version 158.0.4370.61 (Official build) (64-bit) | Pass |
| Safari version 27.0 | Pass |

### Compatibility Requirements

| Requirement ID | Description | Result |
|---------------|-------------|--------|
| NFR16 | The website shall support player management, life adjustments, and resetting in Chrome, Firefox, Edge, and Safari. | Pass |
| NFR17 | The website shall display player cards vertically on narrow mobile screens without overlapping controls. | Pass |
| NFR18 | The website shall display player cards in a responsive layout at desktop screen widths. | Pass |
| NFR19 | The website shall allow users to access all controls without horizontal scrolling at viewport widths from 375 to 1280 pixels. | Pass |
| NFR20 | The website shall keep all fields and buttons usable at 200% browser zoom on a desktop screen. | Pass |

### Summary

The application operated correctly across all tested browsers. On narrow mobile screens, player cards displayed vertically without overlap. Desktop layouts remained responsive and usable, horizontal scrolling was not required between 375px and 1280px viewport widths, and all controls remained functional at 200% zoom.

---

## 4.5 Reliability and Calculation Accuracy

| Requirement ID | Description | Result |
|---------------|-------------|--------|
| NFR21 | The website shall produce the expected life total after each step in a test of 20 consecutive valid additions and subtractions. | Pass |
| NFR22 | The website shall keep all other players' life totals unchanged when adjustments are made to one player. | Pass |
| NFR23 | The website shall keep all life totals unchanged when tested with empty, zero, negative, and decimal adjustment amounts. | Pass |
| NFR24 | The website shall maintain the correct player count and corresponding life totals when players are added or removed. | Pass |
| NFR25 | The website shall reject an adjustment that would produce a total outside JavaScript's safe integer range, from -9007199254740991 to 9007199254740991, without changing any player's life total. | Pass |

### Summary

Twenty consecutive additions and subtractions produced the expected life totals at every step. Adjustments to one player never modified other players' totals. Invalid values left all totals unchanged, player counts remained correct after multiple add and remove operations, and safe-integer boundary testing correctly rejected out-of-range calculations without modifying any player's life total.

---

# 5. Defect Summary

| Severity | Number of Defects |
|-----------|------------------|
| Critical | 0 |
| Major | 0 |
| Minor | 0 |
| Cosmetic | 0 |

No defects were discovered during final testing.

---

# 6. Conclusion

Comprehensive testing was performed against all requirements defined in the Software Requirements Specification. Functional testing verified correct implementation of player management, life tracking, validation, and reset functionality. Non-functional testing confirmed compliance with usability, accessibility, responsiveness, browser compatibility, performance, reliability, and calculation accuracy requirements.

All functional requirements (FR1–FR25) and non-functional requirements (NFR1–NFR25) were successfully verified and passed testing.

**Final Test Status: PASS**

The Multi-Player Life Counter Website satisfies all specified requirements and is approved for release.
