Campaign Wrap Report Automation (Technical Overview)
Summary

This project is an Apps Script-based pipeline that transforms structured campaign data from Google Sheets into fully generated Google Slides reports, enriched with AI-generated narrative content and dynamically inserted chart assets.

System Components

Data Layer

Google Sheets acts as:
primary data source
state management layer
Each row represents a single campaign instance
Key fields include:
delivery metrics (Imps, Reach, VVCR, etc.)
outcome metrics (CVR Lift, Sales Lift, Brand Lift)
asset references (Drive image IDs/URLs)
system fields (Deck URL, Generated At)

Processing Layer (Apps Script)

Core entry point:

createWrapReportsForAllRows()
Row Processing Logic

For each row:

skip if:
row is empty
Campaign Name is missing
Deck URL is populated (idempotency control)
Data Enrichment
writes Generated At timestamp
derives fiscal attributes:
Quarter
Season
Year (FY)
uses helper:
getFiscalAttributes(date)
Context Inference

Enhances AI input by deriving:

campaign type (Brand / Conversion / Full-Funnel)
client category (QSR, Retail, Auto, etc.)
measurement focus (Conversion Lift, Sales Lift, Brand Lift)

Functions:

inferCampaignContext()
inferCampaignType()
inferClientCategory()
inferMeasurementFocus()
AI Integration
API
OpenAI Responses API (POST /v1/responses)
Model: gpt-4.1-mini (configurable)
Prompt Construction
Combines:
raw campaign data (rowData)
inferred context
strict formatting + business rules

Function:

buildAIPrompt(rowData, campaignContext)
Output Parsing

Extracts structured sections:

Summary
Insights
Recommendations

Function:

parseAIResponse(text)
Injection

AI output is merged into dataset:

refreshedRowData["Summary"]
refreshedRowData["Insight"]
refreshedRowData["Recommendation"]
Presentation Layer (Google Slides)
Template-Driven Rendering
Slides template contains placeholder tokens:
{{Summary}}
{{Insight}}
{{Recommendation}}
{{BLS_CHART}}
{{SALES_LIFT_CHART}}
Text Replacement
All fields (raw + derived + AI) are injected via:
presentation.replaceAllText()
Image Replacement
Chart images are pulled from Google Drive
Placeholders are replaced with images at runtime

Functions:

replacePlaceholderWithDriveImage()
findPlaceholderElement()
extractDriveFileId()
Supports nested/grouped elements
Preserves layout by using placeholder bounding box
Output & State Management

After deck creation:

writes back to sheet:
Deck URL
Generated At

This enables:

idempotent execution
rerun safety
workflow tracking
Execution Flow
1. Read sheet data
2. Validate row eligibility
3. Enrich data (timestamps, fiscal fields)
4. Infer campaign + client context
5. Generate AI narrative (Summary / Insights / Recommendations)
6. Create Slides deck from template
7. Replace text placeholders
8. Insert chart images from Drive
9. Save deck
10. Write back Deck URL + timestamps
Design Principles
Idempotent processing
prevents duplicate deck generation
Template-driven presentation
separates logic from design
Extensible mapping system
supports additional charts or fields via configuration
Context-aware AI generation
improves output relevance without manual tagging
Display-value fidelity
uses getDisplayValues() to preserve formatting from Sheets
Extensibility

The system is designed to support:

additional chart types via imageMappings
new placeholders without code restructuring
AI caching (writing outputs back to sheet)
workflow gating (e.g., Status = Ready)
multi-slide / multi-template expansion
Dependencies
Google Apps Script
Google Drive API (native)
Google Slides API (native)
OpenAI API (Responses endpoint)
Result

A scalable, programmatic reporting system that converts structured campaign data into:

formatted presentation decks
AI-generated strategic narratives
dynamically inserted visual assets

All with minimal manual intervention.
