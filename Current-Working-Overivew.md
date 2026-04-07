Campaign Wrap Report Automation (Current State)
Summary

This script is an Apps Script-based automation that generates Google Slides campaign wrap reports from structured data in Google Sheets. It performs row-level validation, enriches data with fiscal attributes, generates a rule-based narrative, injects content into a Slides template, and dynamically inserts chart images from Google Drive.

Core Entry Point
createWrapReportsForAllRows()

This function orchestrates the full pipeline from data ingestion to deck generation.

Data Layer (Google Sheets)
Uses getDisplayValues() to preserve formatting (e.g., %, commas)
Each row represents a campaign
Required fields:
Campaign Name (used for validation)
Report Name (used for deck naming)
Optional/system fields:
Deck URL → prevents duplicate generation
Generated At → timestamp + fiscal derivation
BLS Chart, Sales Lift Chart → Drive image references
Row Processing Logic

For each row:

Skip conditions
if (row.join("").trim() === "") continue;
if (campaignName === "") continue;
if (existingDeckUrl !== "") continue;

This ensures:

no empty rows processed
no incomplete rows processed
idempotent execution (no duplicate decks)
Data Enrichment
Timestamp
sheet.getRange(r + 1, generatedAtColUpdated).setValue(generatedAt);
Fiscal fields (derived from Generated At)
getFiscalAttributes(date)

Outputs:

Quarter (Q1–Q4, fiscal starting July)
Season (Summer, Fall, Winter, Spring)
Year (FY format)
Deck Generation
Template duplication
DriveApp.getFileById(TEMPLATE_ID).makeCopy(...)
Presentation load
SlidesApp.openById(copy.getId())
Placeholder Injection
Data refresh

After writing new fields:

SpreadsheetApp.flush()

Then re-read row to ensure all values are current.

Replacement logic
Object.keys(refreshedRowData).forEach((key) => {
  presentation.replaceAllText("{{" + key + "}}", refreshedRowData[key] || "");
});

Supports:

raw sheet fields
derived fields
generated narrative fields
Narrative Generation (Rule-Based)
Function
buildInsight(rowData)
Inputs
VVCR
CVR Lift
CVR Lift Conf
CVR Type
Advertiser / Report Name
Logic
classifies performance (strong / moderate / mixed)
evaluates statistical significance
constructs:
performance description
outcome interpretation
recommendation
Output

Single string combining:

[Performance] + [Outcome] + [Recommendation]

Assigned to:

refreshedRowData["Insight"]
Image Injection (Google Drive → Slides)
Configuration
const imageMappings = [
  { column: "BLS Chart", placeholder: "{{BLS_CHART}}" },
  { column: "Sales Lift Chart", placeholder: "{{SALES_LIFT_CHART}}" }
];
Process

For each mapping:

Extract file ID from URL or raw ID
Locate placeholder shape in Slides
Insert image using placeholder bounds
Remove placeholder
Key functions
replacePlaceholderWithDriveImage()
findPlaceholderElement()
extractDriveFileId()

Supports:

grouped elements
exact placeholder matching
layout preservation via bounding box
Output & State Management
Write-back to sheet
Deck URL
Generated At
Purpose
prevents duplicate processing
enables reruns via clearing Deck URL
tracks report generation status
Execution Flow
1. Read sheet data
2. Validate row eligibility
3. Enrich data (timestamp + fiscal fields)
4. Create Slides deck from template
5. Refresh row data
6. Generate rule-based Insight
7. Replace text placeholders
8. Insert chart images
9. Save presentation
10. Write back Deck URL + timestamp
Design Characteristics
Idempotent: avoids duplicate outputs via Deck URL
Template-driven: all layout controlled in Slides
Deterministic narrative: no external dependencies (no AI)
Extensible image system: add new charts via imageMappings
Formatting fidelity: uses getDisplayValues() for exact output
Current Limitations
Narrative is rule-based only (no AI)
Insight, recommendation, and summary are not separated
No campaign-type or client-category awareness
No caching or status gating beyond Deck URL
Result

A deterministic, scalable reporting system that converts structured campaign data into fully formatted Google Slides decks with:

dynamic content population
embedded chart visuals
standardized narrative output

If you want, I can next give you a “delta doc” showing exactly what changes when you introduce AI (diff-style).