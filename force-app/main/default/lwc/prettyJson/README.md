# Pretty JSON LWC Component

A Lightning Web Component that displays JSON strings in a beautifully formatted, collapsible viewer using Salesforce Lightning Design System styles.

## Features

- ✅ Pretty JSON formatting with proper indentation
- ✅ Collapsible/expandable objects and arrays
- ✅ Syntax highlighting for different JSON value types
- ✅ Error handling for invalid JSON
- ✅ Accessible (keyboard navigation support)
- ✅ Uses standard Salesforce Lightning Design System (SLDS) styles

## Usage

### On a Lightning Record Page (Recommended)

1. Add the `prettyJson` component to your record page using the Lightning App Builder
2. In the component properties, select a field using the **Field API Name** picker
   - The field should contain JSON data (typically a Long Text Area or Text field)
   - Example: `Account.Description__c` or `Contact.Custom_JSON__c`
3. The component will automatically load and display the JSON from that field

**Note:** The component automatically gets the record ID from the page context, so you don't need to set it manually.

### On a Lightning App Page or Home Page

1. Add the `prettyJson` component to your page using the Lightning App Builder
2. Set the `jsonString` property to your JSON string

### Example JSON String

```json
{
  "name": "John Doe",
  "age": 30,
  "isActive": true,
  "address": {
    "street": "123 Main St",
    "city": "San Francisco",
    "zip": "94102"
  },
  "hobbies": ["reading", "coding", "hiking"]
}
```

### Programmatic Usage

```html
<!-- Using field picker (on record page) -->
<c-pretty-json record-id={recordId} field-api-name="Account.Description__c"></c-pretty-json>

<!-- Using JSON string directly -->
<c-pretty-json json-string={jsonData}></c-pretty-json>
```

```javascript
// In your parent component
jsonData = '{"name": "John", "age": 30}';
```

## Component Properties

- `recordId` (String, auto-populated on record pages): The ID of the record to read from
- `fieldApiName` (String): API name of the field containing JSON (e.g., `Account.Description__c`)
- `jsonString` (String): Alternative - JSON string to display directly (ignored if `fieldApiName` is set)

## Collapsing/Expanding

Click the arrow icons (▶/▼) next to objects and arrays to collapse or expand them. You can also use keyboard navigation (Enter or Space) when focused on a toggle.
