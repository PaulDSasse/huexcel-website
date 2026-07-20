# Data Model: Simple Business Website

**Date**: 2026-05-15  
**Purpose**: Define the entities and data structure for Help You Excel website

## Primary Entity: Business Info

The website displays a single consolidated entity containing all business information.

### Entity: BusinessInfo

| Field | Type | Required | Max Length | Notes |
|-------|------|----------|-----------|-------|
| `businessName` | String | Yes | 100 | "Help You Excel" |
| `businessTagline` | String | Yes | 50 | "Practical Technology Help for Small Businesses" |
| `businessDescription` | String | Yes | 2000 | Full description of services and approach |
| `servicesList` | Array[String] | Yes | N/A | 6 services with descriptions |
| `primaryEmail` | Email | Yes | 255 | "Paul@HuExcel.com" |
| `primaryPhone` | String | No | 20 | Optional phone number |
| `domain` | URL | Yes | 255 | "HUExcel.com" |
| `brandAesthetic` | Object | Yes | N/A | Color scheme: `{ background: "#000000", textColor: "#00FF00", fontFamily: "monospace" }` |

### Sample Data (Static)

```json
{
  "businessName": "Help You Excel",
  "businessTagline": "Practical Technology Help for Small Businesses",
  "businessDescription": "Help You Excel provides affordable, straightforward technology solutions for small businesses and individuals...",
  "servicesList": [
    "Microsoft Excel spreadsheet design and automation",
    "Microsoft Access database development",
    "Simple and affordable video production",
    "Small business technology support",
    "Process organization and workflow improvement",
    "General problem-solving for everyday tech challenges"
  ],
  "primaryEmail": "Paul@HuExcel.com",
  "primaryPhone": null,
  "domain": "HUExcel.com",
  "brandAesthetic": {
    "background": "#000000",
    "textColor": "#00FF00",
    "fontFamily": "monospace",
    "hoverColor": "#00AA00"
  }
}
```

## Secondary Entities: Visual Components

These are rendering patterns derived from BusinessInfo:

### Component: Header

| Field | Source | Notes |
|-------|--------|-------|
| Business Name | `businessName` | Largest, most prominent |
| Tagline | `businessTagline` | Subheading, secondary color |

### Component: Services Section

| Field | Source | Notes |
|-------|--------|-------|
| Section Title | Hardcoded: "Services Include" | Styled header |
| Service Items | `servicesList` | Bulleted or numbered list |

### Component: Footer / Contact

| Field | Source | Notes |
|-------|--------|-------|
| Email Link | `primaryEmail` | `<a href="mailto:...">` |
| Phone Link (if provided) | `primaryPhone` | `<a href="tel:...">` |
| Domain Reference | `domain` | For branding/legal |

---

## Relationships

No cross-entity relationships. Single page displays one BusinessInfo entity with derived rendering components.

---

## Validation Rules

1. **businessName**: Non-empty string, required
2. **businessTagline**: Non-empty string, max 50 chars, required
3. **businessDescription**: Non-empty string, required
4. **servicesList**: Array of 3–10 non-empty strings, required
5. **primaryEmail**: Valid email format (RFC 5322), required
6. **primaryPhone**: Valid phone format (if present), optional
7. **domain**: Valid domain name, required
8. **brandAesthetic.background**: Valid hex color (#RRGGBB), required
9. **brandAesthetic.textColor**: Valid hex color, required, must pass WCAG AA contrast check

---

## State Transitions

None. Website is static; no state changes occur.

---

## Storage

**Location**: Hardcoded in HTML `<script type="application/json" id="business-data">`  
**Format**: Inline JSON object  
**Rationale**: Zero-dependency approach; single page loads all data in one request

**Alternative**: External JSON file (`business-data.json`) with fetch() — simpler to edit, but adds HTTP request

---

## Notes for Implementation

1. **Simplicity**: All data is static. No database, no API, no backend.
2. **Editability**: Business owner edits HTML directly in Visual Studio. Clear comments mark data sections.
3. **Accessibility**: All text supports screen reader access via semantic HTML.
4. **Mobile**: Services list, contact info, and layout adapt via CSS media queries.
5. **WCAG Compliance**: Contrast ratios and semantic structure ensure AA compliance.
