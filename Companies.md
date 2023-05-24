# Assets

Assets will be use to populate the UI

Required assets:

- assets/img/logo.webp

# Folder Structure for a company
```
companies/your_company_name
├── assets/img/logo.webp
├── (assets/img/logo.svg)
├── info.json
```

# Json Documentation

This JSON object is structured as follows:

## Example

```
{
    "name": "Example Company",
    "description": "This is an example company description.",
    "useLogoInsteadOfTextTitle": false,
    "links": {
        "website": "https://example-company.com",
        "jobWebsite": "https://example-company.com/jobs"
    }
}
```

## Properties

### `name`

- Data type: string (required)
- Description: Represents the name of the company.
- Constraints: This should be precisely the same as its parent folder.

### `description`

- Data type: string (optional)
- Description: Represents a description of the object.
- Constraints: None.
- Default: `null`

### `useLogoInsteadOfTextTitle`

- Data type: boolean (optional)
- Description: If set to true, the company logo will be used as the title instead of text.
- Constraints: None.
- Default: `false`

### `links`

- Data type: object (optional)
- Description: Represents all links related to the company.
- Constraints: None.
- Default: `null`

#### `website`

- Data type: string (optional)
- Description: Represents the marketing website of the company
- Constraints: Should start with `https://`
- Default: `null`

#### `jobWebsite`

- Data type: string (optional)
- Description: Represents the job website of the company
- Constraints: Should start with `https://`
- Default: `null`