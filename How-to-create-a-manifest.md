
## Style IDs

Style IDs are formatted as `<author>.<name>.<component_name>`.

`component_name` along with the `.` before it will only be present for components.

All variables must be:
- lowercase
- over 3 characters
- under 20 characters 

## URLs

URLs are parsed regularly, however using `*` will be seen as a wildcard.

You must:
- Define the protocol (`*://` will work)
- Not add a `*` into the domain or near it without a `.` separating it.
 - You must define the domain name.
 - You can replace the subdomain with a `*`. (i.e. `*://*.example.com`)

## Defining Built-in components

To define a built-in component, you add a component style in the `builtin_components` key of the style, using the [last part of the ID](#style-ids) that it will utilize as the key.

Example:
```js
{
  "id": "snakey.example",
  ...
  // The component will have the ID "snakey.example.example" internally.
  "builtin_components" : {
    "example": {
      "name": "Example Component",
      "version": "1.0.0",
      "css_link": "https://example.com/style.css"
    }
  }
}
```

## Defining Settings

To define settings, you use the system similar to defining [built-in components](#defining-built-in-components). The keys `type`, `title` and `default` in the settings object are required.

Setting Types Example:
```js
{
  ...
  "settings" : {
    "text-key": {
      "type": "text",
      "title": "Text Setting",
      "default": "helloworld",
      "quotes": true, // optional, wraps the texts in quotes
      "url": true // optional, wraps the texts in url()
    },
    "number-key": {
      "type": "number",
      "title": "Number Setting",
      "default": 1,
      "suffix": "px" // optional, appends the text to the number
    },
    "dropdown-key": {
      "type": "dropdown",
      "title": "Dropdown Setting",
      "default": "def",
      "options": { // required
        "def": "Default Setting",
        "def2": "Setting 2"
      }
    },
    "bool-key": {
      "type": "boolean",
      "title": "Boolean Setting",
      "default": true,
      "text_if_true": "aaa", // optional, uses this text if the setting is true
      "text_if_false": "aaa" // optional, uses this text if the setting is false
    }
  }
}
```

## Style Schema

| Key | Specs | Description | Default |
|-----|-------|-------------|---------|
| `manifest_ver` | `1` | The version of the manifest. | (required) |
| `style_type` | either [`"style"`](#style-schema) or [`"component"`](#component-schema) | The type of style being loaded. | (required) |
| `name` | string, min 3, max 50 | The name of the style. | (required) |
| `description` | string, max 200 | The description of the style. | *undefined* |
| `version` | string (see [semver.org](https://semver.org/)) | The version of the style. | (required) |
| `tags` | array[string, min 2, max, 20], min 1 | The tags associated with the style. | *undefined* |
| `urls` | array (see [URLs](#urls)) | The URLs the style will match to. | (required) |
| `css_link` | string, url | The URL that points to CSS that the style will use. | (required unless `js_link` exists) |
| `js_link` | string, url | The URL that points to JS that the style will use. | (required unless `css_link` exists) |
| `homepage` | string, url | The homepage to the style. | *undefined* |
| `settings` | object (see [Settings](#defining-settings)) | The settings the style can be configured with. | *undefined* |

### Style Type

| Key | Specs | Description | Default |
|-----|-------|-------------|---------|
| `manifest_ver` | `1` | The version of the manifest. | (required) |
| `style_type` | either [`"style"`](#style-schema) or [`"component"`](#component-schema) | The type of style being loaded. | (required) |
| `id` | string [*(see Style IDs)*](#style-ids) | The ID of the style. | (required) |
| `author` | string, min 3, max 50 | The name of the author. | (required) |
| `urls` | array (see [URLs](#urls)) | The URLs the style will match to. | (required) |
| `simple_url` | string, url | The URL the style mainly uses. Only has the domain and subdomain. | *undefined* |
| `builtin_components` | object (see [Defining Built-in Components](#defining-built-in-components)) | The components to the style. | *undefined* |

### Component Type

| Key | Specs | Description | Default |
|-----|-------|-------------|---------|
| `author` | string, min 3, max 50 | The name of the author. | *parent inheritance* |
| `description` | string, max 200 | The description of the component. | `"Component for <parent_name>"` |
| `default` | boolean | Whether or not it should be enabled when installed. Only should be present for **built-in** components. | `true` |
| `parent_id` | string [*(see Style IDs)*](#style-ids) | The parent ID the component is using. Only should be present for **external** components. | `true` |