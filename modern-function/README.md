# Modern Netlify Function (Web API)

This uses the modern Netlify Functions 2.0 API with standard Web APIs.

## Key Characteristics

- **Export**: Default export
- **Parameters**: `(req: Request, context: Context)`
- **Return**: `Response` object
- **Request Format**: Standard Web API `Request`
- **Response Format**: Standard Web API `Response`

## Function Code

```typescript
import type { Context } from "@netlify/functions";

export default async (req: Request, context: Context) => {
  return new Response("Hello World");
};
```

## Endpoint

`/.netlify/functions/hello`
