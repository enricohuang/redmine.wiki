# Custom Fields API

Custom fields extend Redmine entities with additional data. This read-only API returns all custom field definitions. Admin only.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /custom_fields.json | List all custom fields |

---

## Custom Field Object

### Fields

| Field | Type | Description |
|-------|------|-------------|
| id | integer | Unique identifier |
| name | string | Field name |
| description | string | Field description |
| customized_type | string | Entity type (issue, project, user, etc.) |
| field_format | string | Data type (string, int, date, list, etc.) |
| regexp | string | Validation regex pattern |
| min_length | integer | Minimum length |
| max_length | integer | Maximum length |
| is_required | boolean | Whether field is required |
| is_filter | boolean | Whether field can be used as filter |
| searchable | boolean | Whether field is searchable |
| multiple | boolean | Whether multiple values allowed |
| default_value | string | Default value |
| visible | boolean | Whether field is visible |
| editable | boolean | Whether field is editable |
| possible_values | array | Available options (for list fields) |
| trackers | array | Associated trackers (issue fields only) |
| roles | array | Associated roles (issue fields only) |

### Customized Types

| Type | Description |
|------|-------------|
| issue | Issue custom fields |
| project | Project custom fields |
| user | User custom fields |
| time_entry | Time entry custom fields |
| version | Version custom fields |
| document | Document custom fields |
| group | Group custom fields |

### Field Formats

| Format | Description |
|--------|-------------|
| string | Single line text |
| text | Multi-line text |
| int | Integer number |
| float | Decimal number |
| date | Date picker |
| bool | Checkbox (true/false) |
| list | Dropdown list |
| link | URL |
| user | User selector |
| version | Version selector |
| attachment | File attachment |
| enumeration | Enumeration value |

---

## List Custom Fields

Returns all custom field definitions. Admin only.

### Request

`GET /custom_fields.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/custom_fields.json"
```

**Node.js**
```javascript
const response = await client.get('/custom_fields.json');
const customFields = response.data.custom_fields;

customFields.forEach(cf => {
  console.log(`${cf.id}: ${cf.name} (${cf.customized_type}, ${cf.field_format})`);
});
```

**Python**
```python
response = requests.get(
    f"{base_url}/custom_fields.json",
    headers={'X-Redmine-API-Key': api_key}
)

for cf in response.json()['custom_fields']:
    print(f"{cf['id']}: {cf['name']} ({cf['customized_type']}, {cf['field_format']})")
```

### Response

```json
{
  "custom_fields": [
    {
      "id": 1,
      "name": "Customer",
      "description": "Customer name for the issue",
      "customized_type": "issue",
      "field_format": "string",
      "regexp": "",
      "min_length": null,
      "max_length": 100,
      "is_required": false,
      "is_filter": true,
      "searchable": true,
      "multiple": false,
      "default_value": "",
      "visible": true,
      "editable": true,
      "trackers": [
        {"id": 1, "name": "Bug"},
        {"id": 2, "name": "Feature"}
      ],
      "roles": [
        {"id": 1, "name": "Manager"},
        {"id": 2, "name": "Developer"}
      ]
    },
    {
      "id": 2,
      "name": "Priority Level",
      "description": null,
      "customized_type": "issue",
      "field_format": "list",
      "regexp": "",
      "min_length": null,
      "max_length": null,
      "is_required": true,
      "is_filter": true,
      "searchable": false,
      "multiple": false,
      "default_value": "Medium",
      "visible": true,
      "editable": true,
      "possible_values": [
        {"value": "Low", "label": "Low"},
        {"value": "Medium", "label": "Medium"},
        {"value": "High", "label": "High"},
        {"value": "Critical", "label": "Critical"}
      ],
      "trackers": [
        {"id": 1, "name": "Bug"}
      ],
      "roles": []
    },
    {
      "id": 3,
      "name": "Department",
      "description": "User's department",
      "customized_type": "user",
      "field_format": "string",
      "regexp": "",
      "min_length": null,
      "max_length": 50,
      "is_required": false,
      "is_filter": true,
      "searchable": true,
      "multiple": false,
      "default_value": "",
      "visible": true,
      "editable": true
    }
  ]
}
```

---

## Common Use Cases

### Get Issue Custom Fields

Filter custom fields by type:

```javascript
async function getIssueCustomFields() {
  const response = await client.get('/custom_fields.json');

  return response.data.custom_fields.filter(
    cf => cf.customized_type === 'issue'
  );
}

// Usage
const issueFields = await getIssueCustomFields();
console.log(`Found ${issueFields.length} issue custom fields`);
```

### Get Custom Fields for Tracker

Find fields applicable to a specific tracker:

```python
def get_tracker_custom_fields(tracker_id):
    response = requests.get(
        f'{base_url}/custom_fields.json',
        headers={'X-Redmine-API-Key': api_key}
    )

    fields = []
    for cf in response.json()['custom_fields']:
        if cf.get('customized_type') != 'issue':
            continue

        trackers = cf.get('trackers', [])
        # Empty trackers means all trackers
        if not trackers or any(t['id'] == tracker_id for t in trackers):
            fields.append(cf)

    return fields

# Usage
bug_fields = get_tracker_custom_fields(1)  # Bug tracker
```

### Build Dynamic Form

Generate form fields from custom field definitions:

```javascript
function buildFormField(customField) {
  const base = {
    id: customField.id,
    name: customField.name,
    required: customField.is_required,
    defaultValue: customField.default_value
  };

  switch (customField.field_format) {
    case 'string':
      return {
        ...base,
        type: 'text',
        maxLength: customField.max_length,
        pattern: customField.regexp || undefined
      };

    case 'text':
      return {
        ...base,
        type: 'textarea',
        maxLength: customField.max_length
      };

    case 'int':
    case 'float':
      return {
        ...base,
        type: 'number',
        step: customField.field_format === 'float' ? '0.01' : '1'
      };

    case 'date':
      return { ...base, type: 'date' };

    case 'bool':
      return { ...base, type: 'checkbox' };

    case 'list':
      return {
        ...base,
        type: customField.multiple ? 'multiselect' : 'select',
        options: customField.possible_values.map(pv => ({
          value: pv.value,
          label: pv.label
        }))
      };

    case 'user':
      return { ...base, type: 'user-picker' };

    case 'version':
      return { ...base, type: 'version-picker' };

    default:
      return { ...base, type: 'text' };
  }
}
```

### Validate Custom Field Value

Check if a value is valid for a custom field:

```python
def validate_custom_field_value(custom_field, value):
    errors = []

    # Required check
    if custom_field.get('is_required') and not value:
        errors.append(f"{custom_field['name']} is required")
        return errors

    if not value:
        return errors

    # Length checks
    if custom_field.get('min_length') and len(str(value)) < custom_field['min_length']:
        errors.append(f"{custom_field['name']} is too short")

    if custom_field.get('max_length') and len(str(value)) > custom_field['max_length']:
        errors.append(f"{custom_field['name']} is too long")

    # Regex check
    if custom_field.get('regexp'):
        import re
        if not re.match(custom_field['regexp'], str(value)):
            errors.append(f"{custom_field['name']} format is invalid")

    # List value check
    if custom_field.get('field_format') == 'list':
        valid_values = [pv['value'] for pv in custom_field.get('possible_values', [])]
        if value not in valid_values:
            errors.append(f"{custom_field['name']} has invalid value")

    return errors
```

### Group Custom Fields by Type

Organize fields by their customized type:

```javascript
async function groupCustomFieldsByType() {
  const response = await client.get('/custom_fields.json');

  return response.data.custom_fields.reduce((groups, cf) => {
    const type = cf.customized_type;
    if (!groups[type]) {
      groups[type] = [];
    }
    groups[type].push(cf);
    return groups;
  }, {});
}

// Usage
const grouped = await groupCustomFieldsByType();
console.log('Issue fields:', grouped.issue?.length || 0);
console.log('User fields:', grouped.user?.length || 0);
console.log('Project fields:', grouped.project?.length || 0);
```

---

## Using Custom Fields

### In Issues

When creating or updating issues, use `custom_fields` array:

```json
{
  "issue": {
    "subject": "Bug report",
    "custom_fields": [
      {"id": 1, "value": "ACME Corp"},
      {"id": 2, "value": "High"}
    ]
  }
}
```

For multiple values:

```json
{
  "issue": {
    "custom_fields": [
      {"id": 5, "value": ["tag1", "tag2", "tag3"]}
    ]
  }
}
```

### Filtering Issues

Use custom field filters in issue queries:

```bash
# Filter by custom field value
curl "https://redmine.example.com/issues.json?cf_1=ACME%20Corp"

# Multiple custom field filters
curl "https://redmine.example.com/issues.json?cf_1=ACME%20Corp&cf_2=High"
```

---

## Permissions

This endpoint requires **Administrator** privileges.

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Issues API](REST-API-Issues) - Using custom fields in issues
- [Projects API](REST-API-Projects) - Project custom fields
- [Users API](REST-API-Users) - User custom fields
