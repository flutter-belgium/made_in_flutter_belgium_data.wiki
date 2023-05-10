# Project Documentation

## Assets

Assets will be use to populate the UI

No Required assets

## Folder Structure for a project
```
developers/your_github_username
├── info.json
```

# JSON Documentation

This JSON object is structured as follows:

## Example

```
{
    "githubUserName": "my-github-user-name",
    "name": "My Full Name",
    "description": "This is a description of myself",
    "links": {
        "linkedin": "https://linkedin.com/in/my-linkedin-handle",
        "personalWebsite": "https://my-website.com",
        "freelanceWebsite": "https://my-freelance-website.com",
    }
}
```

## Properties

### `name`

- Data type: string or null
- Description: Represents the full name of the developer.
- Constraints: None.

### `description`

- Data type: string or null
- Description: Represents a brief description of the developer.
- Constraints: None.

### `links`

- Data type: object
- Description: Represents a collection of links related to the developer.
- Constraints: None.

#### `personalWebsite`

- Data type: string or null
- Description: Represents the link to the developers's personal website or null if not available.
- Constraints: None.

#### `freelanceWebsite`

- Data type: string or null
- Description: Represents the link to the developers's freelance website or null if not available.
- Constraints: None.

#### `linkedin`

- Data type: string or null
- Description: Represents the link to the developers linkedin or null if not available.
- Constraints: None.