# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This file is updated automatically as described in [Unreleased Changes](changes/README.md).

---------------------------------------------------------------------------------------------------

## [1.69.0] - 2026-12-03

### Changed

* If a run-library is pending QC or data review, and its run is failed, the failing status will be shown (implicit fail). Both the run and run-library status will be shown in tooltips to clarify.
* When data review is pending for an item, the tooltip will now include the QC status as well as the "Pending data review" status
* When generating/updating notifications, if a run is failed, none of its run-libraries will be marked pending (implicit fail)

## [1.68.0] - 2026-10-07

### Added

* Required metrics, which will appear on a sample even if there is no defined threshold. This will help to identify missing assay configuration and data entry errors.

## [1.67.2] - 2026-08-31

### Fixed

* Updated to latest Cardea version (no user-visible changes)

## [1.67.1] - 2026-07-28

### Fixed

* Inclusion of omitted run samples that are neither library qualification nor full-depth. These will be shown on the Run Details page, but not on the Project Details page (where display depends on the QC step)

## [1.67.0] - 2026-07-23

### Changed

* The assay version is now included in the Assay column of the Cases table
* Tooltips now include "Supplemental" at the top for supplemental items

### Fixed

* "Deleted" archiving status was wrongly being highlighted yellow (incomplete/warning)

## [1.66.1] - 2026-05-05

### Fixed

* When marking case signoffs, the signoff was saved sucessfully, but an "unexpected error" was shown and the signoff would not appear in Dimsum until the next refresh

## [1.66.0] - 2026-05-05

### Added

* Signoff option to self-assign a release
* 'Not applicable' archiving status

### Changed

* MISO links, copy name and ID buttons, and status tooltips within the related run-library tooltips

## [1.65.0] - 2026-03-19

### Added

* Copy ID button for run-libraries on the Library Qualifications, Full-Depth Sequencings, and Omissions lists, and in tooltips on the Cases list (internal view only)
* Completed before and after date filters on the Runs list
* Copy name button for sample names in tooltips on the Cases list
* Tooltip on run-library names on the Run Details page, inluding list of related run-libraries

### Changed

* Buttons for copying case IDs are now "Copy ID" buttons instead of "Copy Name"
* The warning for missing QCs when signing off release approval no longer includes analysis review sign-off

### Fixed

* Checkboxes were included in some tables even when there was no use for them (external view only)

## [1.64.0] - 2026-03-05

### Added

* Button to copy case ID beside "Case Details" text in Assay column on List pages

## [1.63.1] - 2026-03-02

### Fixed

* When the units for a metric were K/M/B, the pass/fail status was not being calculated correctly, affecting whether the cell was shaded red to indicate a failure. Exception: "Min Clusters (PF)" metrics were working correctly.

## [1.63.0] - 2026-02-26

### Added

* Option to sort cases by requisition
* Archiving status case filter
* Archiving column in the Cases list showing the archiving status

### Changed

* sequencing metrics will now show "Analysis Skipped" status instead of "Pending Analysis" when appropriate
* The Case TAT Report will now show "no" for a deliverable category if all of its deliverables are marked with release status N/A
* When adding release approval signoffs, a warning will be shown if any of the selected cases are missing signoffs for any earlier QC steps

### Fixed

* Some icons were missing from the legend dialog for internal users

## [1.62.0] - 2026-02-12

### Changed

* It is now possible to sign off release for multiple deliverables at once

## [1.61.0] - 2026-01-08

### Added

* "Staged" release QC status
* Dialog to indicate when reports are being generated
* "Staged Release" case filter
* Case ID to Case Details page title
* Case Summary Report to both internal and external views

### Changed

* Reports are now grouped into "Download Selected" and "Download All" buttons to indicate which records will be included and whether selection is needed

### Fixed

* In notifications, run-libraries were counted as pending QC while certain metrics were still pending analysis

## [1.60.0] - 2025-12-11

### Added

* Case ID column to Donor Assay Report
* Ability to configure a separate bug report URL for external users

### Changed

* The Log In button will now be focused automatically, so you can press enter to proceed

### Fixed

* Display issues with some error pages
* A clear error message will be shown when page updates and downloads fail due to session timeout, with
  the option to refresh

## [1.59.0] - 2025-10-30

### Changed

* Modified version of tgl report, adding more columns used by MOH

## [1.58.0] - 2025-10-15

### Added

* User Manual section for external users
* External view of Requisition, Donor, and Case Detail pages
* External view of QC Dashboard
* External view of Projects list page
* External view of Project Details page

### Changed

* Users must now be authorized to access Dimsum as either internal or external users
* Home page for external users to the Projects list

## [1.57.1] - 2025-10-09

### Fixed

* The QC in MISO page was showing the same value for all metrics

## [1.57.0] - 2025-10-08

### Added

* Pending Full-Depth Sequencing Top-Up case filter

### Fixed

* When adding multiple filters at once via text entry, sometimes only partial results would display
* Error on QC in MISO page with certain metrics
* results of "incomplete" filters
  * when choosing a step that is evaluated at the case level, all tests and samples within the matching
    cases will be included
  * when choosing a step that is evaluated at the test level, all samples within the matching tests
    will be included
* On the Run Details page, the Library Qualifications and Full-Depth Sequencing tables would disappear
  after filtering if no items matched the filters

## [1.56.0] - 2025-08-21

### Added

* Handling of Tumour Content metric

### Fixed

* In some places, library qualification included run metrics for tests that did not involve a run

## [1.55.0] - 2025-08-07

### Added

* Omissions table to Library Qualification and Full-Depth Sequencing tabs on the Project Details page
* Source for Sample Authenticated metric - will now show pass/fail based on swap detection and "Pending
  Analysis" when unavailable

### Changed

* All deliverable categories are now included in the Case TAT and TAT Trend Reports

## [1.54.1] - 2025-07-04

### Fixed

* QC in MISO feature was not working with pass/fail metrics. These will now be excluded from display in
  MISO instead.

## [1.54.0] - 2025-06-30

### Added

* Support for custom deliverable categories

## [1.53.0] - 2025-06-12

### Added

* Sample Metrics Report, downloadable from Library Qualification and Full-Depth Sequencing tables

### Changed

* The Donor Assay Report is now sorted by projects, and each case's projects and pipelines are also sorted

### Fixed

* Some filters were remaining in the URL after removed from a table
* When choosing to download csv/tsv with headings, the headings were not actually included

## [1.52.3] - 2025-05-29

### Fixed

* The Case QC Report Analysis Review table still showed pass/fail metrics as pending after QC signoff
  was failed

## [1.52.2] - 2025-04-08

### Fixed

* TAT Trend Report showing zero receipt days for all tests

## [1.52.1] - 2025-04-03

### Fixed

* Issues with the TAT Trend Report metrics table and download
  * Receipt rows were showing Extraction values instead of the correct Receipt values
  * Columns were incorrectly labelled "Case Count" instead of "Test Count"
  * Filtering/Paging controls were displayed, but did not work
* The QC in MISO feature was sending truncated values to MISO, which could cause MISO to evaluate a
  metric incorrectly if the value was very close to the threshold
* When filtering by library design, cases using the specified design code only after library
  preparation were not included

## [1.52.0] - 2025-03-06

### Added

* QC Status column on the Full-Depth Summary download sheet

## [1.51.1] - 2025-02-06

### Fixed

* OpenSAML dependency in pom.xml

## [1.51.0] - 2025-02-06

### Added

* More information about case projects in the user manual FAQ

### Changed

* TAT Trend Report column and row name from Case Count to Test Count, Full Case to Full Test

### Fixed

* Error when attempting to display some items with no metrics

## [1.50.0] - 2025-01-30

### Changed

* The Cases list will now show a status of "Sequencing in progress" instead of pending QC or data
  review for sequencing items that are currently running

## [1.49.0] - 2024-12-19

### Added

* Full-Depth Sequencing Collapsed Coverage metric

### Fixed

* The Run Details page Library Design filter was missing some options
* Error creating JIRA Service

## [1.48.0] - 2024-12-17

### Added

* Donor Assay Report Download from the Cases table

### Changed

* Any non-pending QC status will now complete analysis review, release approval, and release steps
* Analysis review, release approval, and release now have QC statuses that indicate both QC passed and
  the release status

## [1.47.1] - 2024-12-06

### Fixed

* Items that have an assay but do not have any metrics should not be displayed on the Case QC Report

## [1.47.0] - 2024-12-05

### Added

* Checkbox to select/deselect all QC gates on TAT trend report

## [1.46.0] - 2024-11-21

### Added

* Deliverable filter to find cases for a specific deliverable

### Changed

* The Case QC Report previously showed the case's assay metrics for every item that was included on
  the report. When an item is from a different requisition that doesn't include the case's assay, the
  metrics that the item was QCed under will now be shown instead. A warning message is still displayed
  when this does not match the case's assay

### Fixed

* Items were not displayed on the Case QC Report if they didn't have metrics under the case's assay
  (mainly affects supplemental samples)
* Case QC Report sample tables were not being displayed

## [1.45.0] - 2024-11-15

### Added

* TAT trend report table metrics

### Fixed

* Creating/updating notifications in JIRA failed if there were too many items because the message was
  too long. Lists containing over 100 items will now be reduced to a summary of the library counts per
  project. If there are over 100 projects, then only a count of the libraries and projects will be
  included

## [1.44.0] - 2024-11-07

### Added

* Omissions table on the Run Details page, showing libraries that are included in the run but not a
  part of any case

## [1.43.0] - 2024-10-31

### Changed

* The DARE Input Sheet download now includes an option for whether to include supplemental samples
* The DARE Input Sheet download now includes a Lane column

### Fixed

* Date inputs submitting before entry is completed. Now requires pressing enter or clicking the submit
  (checkmark) button to submit, similar to text inputs

## [1.42.0] - 2024-09-30

### Changed

* Links to MISO have been updated

## [1.41.0] - 2024-09-19

### Added

* TAT Trend report legend for colour by gate

### Fixed

* TAT Trend Report color by gate feature to work correctly with time range grouping
* 'OVERDUE' being shown for completed sequencing gates if there was a failed run where the run-library
  did not have its (unnecessary) QC completed

## [1.40.1] - 2024-09-05

### Fixed

* Security patches

## [1.40.0] - 2024-08-15

### Added

* TAT trend report generated from the Cases list in Dimsum using the same filters
* Support for entering a list of values for text filters

### Changed

* The Case QC Report now displays "CASE STOPPED" along with the stop reason if the case is stopped,
  and correctly shows incomplete sign-offs as "N/A (case stopped)"

## [1.39.0] - 2024-08-06

### Changed

* Added note to Omissions page help that closed projects and pipeline "Sample Tracking only" are not
  included
* Failed run-libraries will now be excluded from the downloadable DARE Input Sheets

### Fixed

* DV200 library metric values were not being displayed

## [1.38.1] - 2024-07-04

### Fixed

* Display of Analysis Review pass/fail metrics

## [1.38.0] - 2024-06-27

### Added

* Details of turn-around time features to user manual

### Changed

* The Case QC Report's default filename when printing to PDF will always use the requisition name and
  never the group ID

## [1.37.0] - 2024-06-13

### Added

* Pending extraction transfer case filter
* Requirement for extraction sample (or aliquot) transfer to complete extraction step. A new icon is
  used to indicate samples pending transfer

## [1.36.0] - 2024-06-06

### Added

* Columns for days spent on loading, sequencing, and QC for library qualification and full-depth
  sequencing in the Case TAT Report
* Ability to link to requisitions by name: `/requisitions/by-name/<name>`

## [1.35.0] - 2024-05-30

### Added

* Display a count of the selected items in a table

## [1.34.0] - 2024-05-23

### Added

* case start and end date filters

## [1.33.0] - 2024-05-09

### Added

* Support for requisitions with multiple assays. A sample that is used for multiple assays may now
  show multiple requirements for the same metric

### Changed

* The format of case IDs has changed. When requesting a case page using an old case ID, an attempt is
  made to determine the updated case ID and redirect you to the intended page

## [1.32.0] - 2024-05-07

### Added

* FAQ section in User Manual
* QC status, user, and notes in tooltips for QC item and QC status tooltips
* Pending Release filter to find cases pending release for a specific deliverable
* Separate columns for clinical report, data release, and all deliverables combined on the Case TAT Report
* More project tracking details in User Manual
* Copy Name button for sample/library names

### Fixed

* Analysis review QC notes were missing from the Case QC Report
* Some columns on the Case TAT Report showed a completion date whether the step was passed (completed)
  or failed (not completed)

## [1.31.0] - 2024-04-18

### Added

* Project and library design filters for Library Qualification and Full-Depth Sequencing tables on the
  Run Details page

## [1.30.0] - 2024-04-11

### Added

* Case TAT report generated from the Cases list and uses the same filters that are applied to the list

### Changed

* Analysis review will be marked 'N/A' for cases where none of the deliverables require analysis review

### Fixed

* Library qualification and full-depth sequencing would be highlighted as incomplete if an item had
  failed run QC with run-library QC left incomplete. These should be considered completed (failed)

## [1.29.0] - 2024-03-28

### Added

* Format option for case downloads, allowing CSV and TSV formats in addition to Excel
* Full-Depth Summary Download from the Cases table
* DARE Input Sheet Download from the Cases table

### Changed

* Button text in first "Case QC" dialog from "Submit" to "Next" to clarify that there will be another step

## [1.28.1] - 2024-03-25

### Fixed

* Error when attempting to record sign offs

## [1.28.0] - 2024-03-14

### Added

* Dashi icon linking to relevant reports at the top of the Run Details and Project Details pages
* New metrics for cfMeDIPs assays

### Changed

* The "Passed" QC status will now be displayed as "Approved"
* Moved the Case Details link from the assay name to a clearer "Case Details" text node

## [1.27.1] - 2024-03-07

### Fixed

* The 'Pending: Release Approval' and 'Pending: Release' filters (without a deliverable type specified) were not including all of the appropriate cases
* The "Pending: Release Approval - Data Release" and "Pending: Release Approval - Clinical Report" filters were not including stopped cases

## [1.27.0] - 2024-03-01

### Added

* Dropdown on the Case QC Report to choose which deliverable type(s) to include in the report

## [1.26.0] - 2024-02-29

### Added

* Separate options for Data Release and Clinical Report in Pending, Completed, and Incomplete filters
* Ability to sign off cases for Analysis Review, Release Approval, and Release directly from Dimsum

### Changed

* Release sign-offs are now tied to a deliverable such as a clinical report or fastQs. Separate
  sign-offs are required for each deliverable that is configured for the project
* Analysis review and release approval sign-offs are now tied to a deliverable type - Clinical Report
  or Data Release. Separate sign-offs are required for each deliverable type that is configured for
  the project

### Fixed

* The pending work icon was not appearing when the previous step was "N/A"
* Some metrics with reported values of zero were wrongly displayed as "Not Found," and their highlighting was inconsistent
* Pending Release Approvals and Releases were not counted for stopped cases in the project summary

## [1.25.1] - 2024-02-16

### Fixed

* Some JIRA tickets were not being closed automatically after QC was completed

## [1.25.0] - 2024-01-29

### Added

* Range selection by allowing users to click a row, hold the Shift key, and click another row, thereby toggling the selection state of all rows in between
* Sort by QC status in Receipt, Extraction, Library Qualification, and Full-Depth Sequencing QC step tables

### Fixed

* The QC in MISO function would error and not respond if an assay contained a metric with a range threshold (between x and y)
* When using the QC in MISO function, a single assay was used to choose the metrics to relay to MISO. This means that MISO would display the wrong metrics for samples with a different assay

## [1.24.0] - 2024-01-18

### Changed

* Some tests may not have a library qualification step

## [1.23.0] - 2024-01-04

### Added

* Support for missing smMIPS assay metrics

### Changed

* Release approval and release steps are now required even for stopped cases

### Fixed

* Steps that were skipped due to the case being stopped could still be shown as overdue

## [1.22.1] - 2023-12-18

### Fixed

* Skipped (N/A) steps were displayed as "BEHIND SCHEDULE"

## [1.22.0] - 2023-12-14

### Added

* Handling for paused cases, including "CASE PAUSED" text in Assay column, and paused case filter
* MISO link next to assay names in Cases table and at the top of the Case QC Report

### Changed

* Improved display of case-level turn-around time, including days remaining

## [1.21.0] - 2023-11-30

### Added

* Incomplete filter to Case QC Report page
* Option to sort cases by urgency

### Changed

* Cases are now sorted by urgency by default

## [1.20.0] - 2023-11-23

### Added

* Indications of cases behind schedule and overdue (Start Date column)
* Days remaining (or "OVERDUE") for pending steps in Cases table

### Changed

* Replaced the default Spring "Whitelabel Error Page" with custom error page

## [1.19.0] - 2023-11-09

### Added

* Pipeline filter to Project list table filters

### Changed

* Metric values are now truncated instead of rounding for display. e.g. 12.999 will now be displayed
  as "12.99" instead of "13.00"

### Fixed

* Display of samples that have no metrics
* Updating notifications failed if any requisitions included supplemental samples that did not have
  their own fully defined assay

## [1.18.0] - 2023-10-05

### Changed

* Collapse lane-level values to reduce run metric visual clutter

## [1.17.0] - 2023-09-28

### Changed

* Action buttons now appear at both top and bottom of the table

### Fixed

* Removed QC report button from Requisition Details page

## [1.16.0] - 2023-09-20

### Changed

* Renamed steps:
  * Informatics Review -> Analysis Review
  * Draft Report -> Release Approval
  * Final Report -> Release

## [1.15.0] - 2023-09-14

### Added

* Copy button next to Donor name and External Donor name to copy the name to clipboard

### Changed

* The way cases are loaded; uses the case data from live Cardea API instead of QC-Gate-ETL files

## [1.14.0] - 2023-08-03

### Added

* QC notes on Case QC Report

### Fixed

* TGL Tracking Sheet was showing reversed coverage requirements for tumour vs. normal

## [1.13.0] - 2023-07-27

### Added

* Support for median insert size metric

## [1.12.0] - 2023-07-13

### Added

* Copy button next to run and requisition names to copy the name to clipboard

### Changed

* Updated case definition in user manual

### Fixed

* Broken links and images within user manual

## [1.11.0] - 2023-07-05

### Added

* TGL Tracking Sheet project downloads

## [1.10.1] - 2023-06-29

### Fixed

* Project list was failing to load and showing "NO DATA"

## [1.10.0] - 2023-06-28

### Added

* Preliminary values for full-depth WG coverage and WT clusters metrics. These (single lane total)
  values will be shown when available if the final (call ready) value is not yet available
* Page controls at the bottom of tables

### Changed

* Default page size for all tables to 50

## [1.9.2] - 2023-06-15

### Fixed

* yield showing not found instead of zero if sample volume or concentration is zero

## [1.9.1] - 2023-05-18

### Fixed

* Display of thresholds with min/max values of zero

## [1.9.0] - 2023-05-11

### Added

* A date range for the summary table on the Project Details page. This includes:
  - dropdown of common ranges (today, yesterday, this week, etc.)
  - custom ranges

### Fixed

* display of "Yield (Qubit)" metric
* tests that skip a gate should be counted as having completed that gate

## [1.8.1] - 2023-04-28

### Fixed

* Case QC Report was showing the wrong sign-offs for run-level categories
* Report generated date on Case QC Report was off by one day
* Autocomplete suggestions not appearing

## [1.8.0] - 2023-04-20

### Added

* Clicking a count on the Project List page or the Summary table of the Project Details page links to relevant filtered project details table
* case filter for library design, which applies to all tables in Project/Donor/Requisition/Case Detail pages' tabbed interface

### Changed

* Project Summary Counts (in project Details Page) with Filters now display Pending, Pending QC, and completed counts
* Allow "QC in MISO" with different assays/designs together in run details page

### Fixed

* data for the wrong donor could be included in Informatics Review metrics on the Case QC Report
* sorting and displaying cases when start date and/or latest activity cannot be determined

## [1.7.0] - 2023-04-06

### Added

* The summary table now match any filters applied to the other tables on the Project Details page and displays the counts of completed items at each gate accordingly
  - Project detail table with any Completed Gate filter will now show stopped cases as well for consistency with the counts table
* Case QC Report page

## [1.6.0] - 2023-03-30

### Added

* Project summary table on project detail page that displays counts of items at each QC gate that are pending, pending QC, completed

## [1.5.0] - 2023-03-22

### Added

* New case filters for all tables within Detail pages, which allow filtering by:
  - Test
  - Stopped case
  - Completed gate
* Support for EM-Seq assay metrics

## [1.4.0] - 2023-03-16

### Added

* Tests table now appears on the tabbed interface on Project, Donor, Requisition, and Case Details pages
* Projects list page

### Changed

* Turn-Around Time will not be displayed for stopped cases

## [1.3.0] - 2023-03-09

### Added

* tooltip on "CASE STOPPED" text to display the stop reason
* ability to handle renamed metrics:
  * Total Clusters (Passed Filter)
  * Pipeline Filtered Clusters
  * Mean Bait Coverage

### Changed

* Cases now belong to a single requisition, and will include samples from other requisitions only
  when explicitly added as supplemental samples
* Case start date is now determined based on samples in the case's primary requisition, and excludes
  supplemental samples
* Items that have passed QC under an assay different from the case's assay are now indicated in
  Case views. The assay is also now displayed in the detailed tooltip

### Fixed

* Changed references to previous name, 'Dim Sum', to 'Dimsum'

## [1.2.0] - 2023-01-20

### Changed

* Help link in the header now links to the user manual

## [1.1.1] - 2023-01-04

### Fixed

* Metric columns that are n/a for all samples should be hidden

## [1.1.0] - 2022-12-15

### Added

* Omissions list page

### Fixed

* Filter options meant for other pages were appearing on the Run Details page

## [1.0.1] - 2022-12-08

### Fixed

* The Library Qualifications table on detail pages was showing the wrong items

## [1.0.0] - 2022-12-08

### Added

* Add tabbed interface for details page

### Changed

* Change to open external links in new tab
* Improved "pending" filters when applied to tables other than the Cases table
* Notification tickets' description to include instructions for permanently
  closing the ticket
* Notification ticket summary format for easier email filtering (RUN_NAME Dimsum
  Run QC)

## [0.1.0] - 2022-11-17

### Added

* Changelog

