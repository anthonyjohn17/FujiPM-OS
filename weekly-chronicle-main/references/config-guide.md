# Configuration guide

`config.json` personalizes this skill. It is created on first run and read on every run. You may edit it by hand.

## Fields

### identity

Used for the external week note opening.

```json
{
  "identity": {
    "label": "Indie developer",
    "intro_blockquote": "One sentence about yourself for the external note."
  }
}
```

- `label`: Short tag for internal reference.
- `intro_blockquote`: One-line blockquote intro on the public note.

### categories

Users do **not** need to predefine categories. On first run the skill clusters 5–8 themes from logs, shows them for approval, then writes them here. Later runs extend or refine.

Initial state:

```json
{
  "categories": []
}
```

Example after first run:

```json
{
  "categories": [
    {
      "name": "Product engineering",
      "keywords": ["deploy", "bug", "feature", "code", "release", "test"],
      "added_at": "2026-03-23",
      "source": "auto"
    },
    {
      "name": "Content",
      "keywords": ["article", "newsletter", "short video", "script"],
      "added_at": "2026-03-23",
      "source": "auto"
    }
  ]
}
```

- `name`: Category label (user-renamable).
- `keywords`: Anchors for future sorting.
- `added_at`: First seen date.
- `source`: `"auto"` or `"user"`.

### external_report

Controls title, tone, and structure of the public note.

```json
{
  "external_report": {
    "title_pattern": "Week note #{{number}} | {{date_range}}",
    "topic_count": "3-5",
    "style_notes": "Concrete facts and numbers; end each topic with one bold takeaway.",
    "closing_section": "Next week",
    "target_audience": "Peers and interested readers"
  }
}
```

- `title_pattern`: `{{number}}` auto-increments; `{{date_range}}` is filled from the week.
- `topic_count`: How many themes to include.
- `style_notes`: Extra editorial constraints.
- `closing_section`: Heading for the closing block.
- `target_audience`: Shapes depth and tone.

### sensitive_filters

Categories of content to strip from the **external** note.

```json
{
  "sensitive_filters": [
    {
      "category": "Investments",
      "description": "Tickers, amounts, returns",
      "examples": ["bought XX", "options gain XX"]
    },
    {
      "category": "Hiring",
      "description": "Candidate names, interview notes, compensation",
      "examples": ["interviewed Jane Doe", "offer at XX"]
    },
    {
      "category": "Operating metrics",
      "description": "Followers, revenue, conversion",
      "examples": ["+500 subscribers", "revenue XX"]
    },
    {
      "category": "Security",
      "description": "VPN setup, keys, internal hosts",
      "examples": ["server IP", "API key"]
    }
  ]
}
```

### file_naming

```json
{
  "file_naming": {
    "internal": "weekly_internal_{{start_date}}-{{end_date}}.md",
    "external": "weekly_external_{{start_date}}-{{end_date}}.md",
    "date_format": "YYYYMMDD"
  }
}
```

## Full example

See `assets/config-template.json`.
