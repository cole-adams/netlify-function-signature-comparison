# Legacy Netlify Function (Lambda-Compatible API)

This uses the legacy Lambda-compatible API for backwards compatibility.

## Key Characteristics

- **Export**: Named export `handler`
- **Parameters**: `(event, context)`
- **Return**: Object with `{ statusCode, body }`
- **Request Format**: AWS Lambda `event` object
- **Response Format**: Lambda response object

## Function Code

```typescript
import type { Handler } from "@netlify/functions";

export const handler: Handler = async (event, context) => {
  return {
    statusCode: 200,
    body: "Hello World",
  };
};
```

## Endpoint

`/.netlify/functions/hello`
