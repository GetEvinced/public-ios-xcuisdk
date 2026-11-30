# XCUI SDK Changelog

## [1.36.2] - 2026-11-30

- Improvement: When `reportStored(assert:)` or `stopAnalyze(assert:)` fails, the XCTest message lists each issue (severity, rule, a short description, and the element) and states the issue count and the screen count. It used to report only the number of failing screens. Up to 20 issues are listed, and each description is cut at 100 characters. Needs Review issues follow `needsReviewConfig`. Pass and fail behavior is unchanged.
- Fix: Color Contrast keeps text at the long ends of a wide or tall element in the sample. It no longer reports a false positive when that text was trimmed away.
- Fix: Icon Contrast reports a compact low-contrast glyph. A mark that meets the 3:1 ratio is not reported.

## [1.36.1] - 2026-11-05

- Fix: Interactable Role no longer flags links that announce a link role description, and reports fewer false positives on inline links.
- Fix: Ignored by Assistive Technology no longer flags a button inside an accessible wrapper that has the same frame.
- Fix: When `EvincedEngine.testCase` is set, reports and scans are named after the running XCTest method, including when `evAnalyze()` or `reportStored()` is called from a helper or from `tearDown`. They used to take the name of the calling function. Dashboard history for these tests now groups by test name. A `function:` value you pass yourself is kept.
- Fix: When `report()` or `reportStored()` is called from `setUp` or `tearDown`, the baseline file is named after the test method. If that file doesn't exist yet, compare uses the existing file named after `setUp` or `tearDown`. Baselines saved from the test body or a helper keep their current names.
- Fix: Simulators are reported as virtual devices, including models the SDK doesn't recognize yet. Added device names for iPhone 17, iPhone 17 Pro, iPhone 17 Pro Max, iPhone Air, iPhone 17e, iPhone 18 Pro, iPhone 18 Pro Max, iPhone Duo, iPad Air 11-inch and 13-inch (M4), and iPad Pro 11-inch and 13-inch (M5). An unknown model shows its identifier, for example `Simulator (iPhone18,9)`.

## [1.36.0] - 2026-10-26

- Feature: Needs Review. Issues that need manual review are tagged in HTML and CSV reports and counted separately in the HTML summary. CSV reports have a new "Needs Review" column after "Severity". Include, exclude and baseline filters can select these issues. Automation APIs count them by default (`issues()`, `hasIssues()`, `isOk`, `assert()`, `hasNewIssues()`). Set `needsReviewConfig.mode` to `.reportOnly` to keep them in saved reports only, or to `.disabled` to remove them from results and reports. The default is `.enabled`.
- Feature: Needs Review helpers: `Issue.isNeedsReview`, `needsReviewIssues()` and `hasNeedsReviewIssues()` on reports and App Scanner results, `IssueFilter().needsReview()`, and a `needsReview` parameter on `BaselineIgnoreFilter` and `BaselineIssueFilter`.
- New validation: Meaningful Button, an LLM-assisted cloud validation that checks whether a button's text says what happens when it's activated. It runs with Meaningful Heading whenever cloud validations are enabled and is available as `IssueType.meaningfulButton`. Its issues are marked Needs Review, so by default they count in `issues()` and `assert()`. Set `needsReviewConfig.mode = .reportOnly` to keep them out.
- Improvement: Label in Name matches words more accurately.
- Improvement: The error for an expired offline token tells you to contact support@evinced.com for a new one.
- Improvement: Tappable Area sizes in HTML and CSV reports show up to two decimal places. They used to be rounded to whole numbers.
- Fix: `IssueType` has the missing `conflictingTraits` case. Conflicting Traits issues have an issue type and can be used in `BaselineIgnoreFilter`.
- Fix: Meaningful Heading checks headings that sit directly above a tab bar or navigation bar. It used to skip them.
- Fix: Label detection no longer merges captions that are far apart on one line. An editable text view is no longer labeled by its own text or placeholder.
- Fix: Ignored by Assistive Technology no longer misses buttons whose title text has the same frame as the button.
- Fix: App Scanner no longer crashes when it saves an empty app navigation graph.
- Stability improvements

## [1.35.0] - 2026-09-01

- New validation: Meaningful Heading — LLM-assisted cloud validation that checks whether each heading accurately describes the content that follows it (WCAG 2.4.6). Disabled by default; enable via `InitOptions.cloudValidations` or per-call on `report()`, `reportStored()`, `stopAnalyze()`, and `evReport()`. Results are flagged for review as LLM-assisted findings.
- New validation: Conflicting Traits for iOS — flags elements whose accessibility traits contradict one another.
- Fix: App Scanner crawls hold up better on real apps — the UI settles before capture, and back navigation improves.
- Fix: App Scanner long scans are safer — lighter recovery after a crash, and the scan stops if free disk space drops below 1 GB.
- Fix: Reduced false positives and false negatives in the Accessible Name, Type in Label, Label in Name, Visible Labels, and Color Contrast rules (engine 2.18.0).
- Stability improvements

## [1.34.0] - 2026-07-31

- Feature: Introduced App Scanner for automated app accessibility scanning
- Stability improvements

## [1.33.0] - 2026-06-18

- New validation: Screen Orientation (iOS, WCAG 1.3.4) - detects apps that lock content to a single orientation. Disabled by default.
- New validation: Ignored By Assistive Technology (iOS) - detects elements that are incorrectly hidden from VoiceOver and other assistive technologies
- Fix: Session names in Continuous Mode incorrectly showing setUpWithError() instead of the actual test method name on the Platform
- Fix: False positive in Visible Labels for SwiftUI Toggle
- Fix: Missing violations for elements in WebView content and unlabeled actionable nodes
- Fix: Visible Labels layout calculation for horizontal gap on iOS
- Improvement: Improved Instruction in Name validation accuracy
- Stability improvements

## [1.32.1] - 2026-03-19

- Improved Label in Name, Accessible Name and Alternative Text validations
- Stability improvements

## [1.32.0] - 2026-02-26

- New: Added support for an enhanced mobile platform with a refreshed, more intuitive UI
- Stability improvements

## [1.31.9] - 2026-02-12

- Stability improvements

## [1.31.8] - 2026-02-09

- Fixed report attachment file extensions when custom report names contain dots
- Stability improvements

## [1.31.7] - 2026-01-28

- New feature: configurable compliance mapping, including WCAG, EAA, and Section 508
- Fix: Tappable Area issues on iOS now use pt (instead of dp) in metadata
- Stability improvements

## [1.31.6] - 2026-01-19

- Improved label validation accuracy
- Added Flutter support
- Stability improvements

## [1.31.4] - 2025-11-10

- Improved Label in Name, Color Contrast and Invalid Range Values validations
- Stability improvements

## [1.31.3] - 2025-10-21

- Label in Name validation improvement
- Baseline IgnoreFilter creation ergonomics improvement
- Deprecated validations: Label Capitalization, Sentence-Like Label, Colliding Controls, Accessibility Not Enabled

## [1.31.2] - 2025-10-06

- Improved Accessible Name and Label In Name validations
- Stability improvement

## [1.31.1] - 2025-09-18

- Improve elements detection for non-visible components.

## [1.31.0] - 2025-09-16

- Baseline Comparison Enhancements: Introduce new baseline flow, enhance IgnoreFilters capabilities, and Automate test failure logic.

## [1.30.0] - 2025-09-09

- Added support for React Native
- Increased minimum iOS deployment target to 15.0

## [1.29.0] - 2025-07-28

- Added Baseline Report Comparison: You can now compare the results of your latest accessibility scan against a predefined baseline report, making it easier to identify a11y regressions and track changes over time
- Added Visible Label Validation: New validation that checks whether elements requiring user input have a visible label
- Stability improvement

## [1.28.0] - 2025-06-25

- Stability improvement

## [1.27.0] - 2025-06-15

- Stability improvement
- Upgraded the integrated WDA (WebDriverAgent) to the latest version for improved compatibility and ongoing enhancements

## [1.26.4] - 2025-05-14

- Added support for filtering issues by the Overlapping Controls type
- Stability improvement

## [1.26.3] - 2025-04-29

- Stability improvement

## [1.26.2] - 2025-03-25

- Improved stability of WebView content validations

## [1.26.1] - 2025-03-10

- Stability improvement

## [1.26.0] - 2025-02-04

- Added support if the Target Application is not specified in the UITest target
- Stability improvement

## [1.25.0] - 2025-01-27

- Added AA Validation support for Tappable area
- Added Export CSV report
- Stability improvement

## [1.24.0] - 2024-11-19

- Added Invalid Range Values validation
- Stability improvement

## [1.23.2] - 2024-11-01

- Stability improvement

## [1.23.1] - 2024-10-17

- Updated open source software license information
- Stability improvement

## [1.23.0] - 2024-10-02

- Introduced save report strategy feature
- Stability improvement and bug fix

## [1.22.1] - 2024-09-04

- Improved Tappable Area validation for inline links cases
- Stability improvement and bug fix

## [1.22.0] - 2024-08-22

- Introduced EarlGrey 2.0 support for continuous mode
- Changes Tappable Area validation severity type from “Best Practice“ to “Serious”
- Stability improvement and bug fix

## [1.21.0] - 2024-08-07

- Added no issues report as a part of public API
- Fixed Accessible Name Starts with Label
- Fixed hiding HTML header tags
- Fixed HTML report logo for iframes

## [1.20.0] - 2024-07-30

- Added Label In Name validation
- Added Accessible Name Starts With Label validation
- Added Conflicting Type In Label validation

## [1.19.2] - 2024-07-05

- Stability improvement and bug fix

## [1.19.1] - 2024-06-06

- Stability improvement and bug fix

## [1.19.0] - 2024-04-30

- Added export of a list of all scanned elements that do not have accessibility issues
- Stability improvement and bug fix

## [1.18.3] - 2024-04-01

- Improved the color contrast validation logic

## [1.18.1] - 2024-03-27

- Improved the new HTML representation
- Improved the special characters validation
- Stability improvement and bug fix

## [1.18.0] - 2024-03-14

- Added improved HTML reports

## [1.17.0] - 2024-03-06

- Added new validations: Dynamic Fonts and Text Clipped
- Improved Alternative Text validation logic
- Stability improvement and bug fix

## [1.16.0] - 2024-02-29

- Stability improvement and bug fix

## [1.15.0] - 2024-01-15

- Introduced the deduplication feature for the continuous mode

## [1.14.0] - 2023-12-27

- Added uploading report feature to Evinced Platform

## [1.13.0] - 2023-12-18

- Stability improvement and bug fix

## [1.12.0] - 2023-10-27

- Excluded keyboard for accessibility validations
- Added export of meaningful accessibility labels

## [1.11.2] - 2023-09-20

- Added a new validation (instruction in name)
- Fixed isAccessibilityElement = false not being recognized
- Stability improvement

## [1.11.1] - 2023-05-30

- Fixed meaningful accessible names and meaningful alternative text logic

## [1.11.0] - 2023-05-25

- Added validation criteria to JSON and HTML output reports

## [1.10.0] - 2023-05-16

- Improving color contrast algorithms using OCR technology

## [1.9.0] - 2023-05-05

- Add new alternative text validation support
- Fixed iPadOS support issues
- Fixed filter issues;
- Stability improvement and bug fix

## [1.8.0] - 2022-12-27

- Options to make report name as a function name
- The reportStored() method returns a list of reports
- Stability improvement and bug fix

## [1.7.0] - 2022-09-23

- Ability to save screenshot into file
- New functionality added for ability to trace from where report()/analyze() was called
- stopAnalyze() now creates report of display in continuous mode
- Stability improvement and bug fix

## [1.6.0] - 2022-08-23

- Change log file is added
- Color Contrast rule configuration is introduced in rule-config
- Additional options to customize SDK behavior is introduced
- Stability improvement and bug fix

## [1.5.0] - 2022-07-23

- Customize report name

## [1.4.0] - 2022-07-12

- New Relic analytics, create a new dashboard for mobile SDKs in New Relic admin panel with data visualization
- Adding RuleConfig options to manage the ability to disable/enable a11y rules and their customization as well
- API change: move screenshotOptions to InitOptions

## [1.3.1] - 2022-06-28

- Stability improvement and bug fix

## [1.3.0] - 2022-05-09

- Continuous Mode is introduced
- Issue filtering with recursion
- Added Severities and issue types enums
- Drop Objective C support
- Few fixes

## [1.1.4] - 2022-02-08

- Stability improvement and bug fix

## [1.1.3] - 2021-12-16

- Stability improvement and bug fix

## [1.1.2] - 2021-11-23

- Stability improvement and bug fix

## [1.1.1] - 2021-10-28

- Stability improvement and bug fix

## [1.0.0] - 2021-09-12

- XCUI SDK for automated accessibility testing has been released
