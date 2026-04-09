## Dependencies

```
sudo apt install jq -y
```

## Usage Example

Replace https://URL:PORT with the domain you want to run the Burp Suite API scan against.

```
jq '
def fix_content:
  if type == "object" and has("content") then
    .content = {
      "application/json": (
        .content["application/json"]
        // (
          if (.content | type) == "object" then
            (.content | to_entries[0].value)
          else
            null
          end
        )
        // {
          "schema": {
            "type": "object",
            "properties": {
              "burp_body": { "type": "string" }
            }
          }
        }
      )
    }
  else . end;

def fix_parameters:
  if type == "object" then
    .parameters = (
      (.parameters // [])
      | map(
          if type == "object" and has("schema") then
            if (.schema | has("type") | not) then
              .schema.type = "string"
            else .
            end
          else .
          end
        )
      + [{
          "name": "burp_test",
          "in": "query",
          "required": false,
          "schema": { "type": "string" }
        }]
    )
  else . end;

walk(
  if type == "object" then

    (if has("description") then .description = "Sanitized for Burp" else . end)

    | (if has("requestBody") then .requestBody |= fix_content else . end)

    | (if has("responses") then
        .responses |= with_entries(.value |= fix_content)
      else . end)

    | fix_parameters

    | (if has("delete") then
        .post = .delete | del(.delete)
      else . end)

  else .
  end
)

| .servers = [{"url": "https://URL:PORT"}]
| .info.description = "Sanitized OpenAPI for Burp Suite"
' swagger.json > burpsuite-apiscan-swagger.json
```
