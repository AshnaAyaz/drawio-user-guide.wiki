<html>
<body>
<!--StartFragment--><html><head></head><body><h2>Summary</h2>
<p>This page describes a <strong>fictional Diagram API</strong> that lets developers get a diagram and export it from their own apps. It was created for this documentation project to show how such an API could be documented. It is <strong>not</strong> an official draw.io API.</p>
<p><strong><a href="https://claude.ai/chat/SWAGGERHUB-LINK">Open the full API documentation on SwaggerHub</a></strong></p>
<h2>Endpoints</h2>

Endpoint | What it does | Benefit
-- | -- | --
GET /diagrams/{diagramId} | Returns the details of one diagram, such as its name, pages, and last change | Show diagram information in your app without opening the editor
POST /diagrams/{diagramId}/export | Exports a diagram to PNG, SVG, or PDF and returns a download link | Create images of your diagrams automatically, for example for reports


<h2>Example requests</h2>
<p>Get the details of a diagram:</p>
<pre><code>GET https://api.example.com/v1/diagrams/holiday-request
</code></pre>
<p>Export the first page of a diagram as a PNG:</p>
<pre><code>POST https://api.example.com/v1/diagrams/holiday-request/export
Content-Type: application/json

{
  "format": "png",
  "page": 1
}
</code></pre>
<p>For all parameters, responses, and error codes, see the <strong><a href="https://claude.ai/chat/SWAGGERHUB-LINK">full API documentation on SwaggerHub</a></strong>.</p>
<h2>Related topics</h2>
<ul>
<li>[[Export Formats]]</li>
<li>[[How to Export a Diagram]]</li>
</ul></body></html><!--EndFragment-->
</body>
</html>## Summary

This page describes a **fictional Diagram API** that lets developers get a diagram and export it from their own apps. It was created for this documentation project to show how such an API could be documented. It is **not** an official draw.io API.

**[[Open the full API documentation on SwaggerHub](https://claude.ai/chat/SWAGGERHUB-LINK)](SWAGGERHUB-LINK)**

## Endpoints

| Endpoint | What it does | Benefit |
|---|---|---|
| **GET /diagrams/{diagramId}** | Returns the details of one diagram, such as its name, pages, and last change | Show diagram information in your app without opening the editor |
| **POST /diagrams/{diagramId}/export** | Exports a diagram to PNG, SVG, or PDF and returns a download link | Create images of your diagrams automatically, for example for reports |

## Example requests

Get the details of a diagram:

```
GET https://api.example.com/v1/diagrams/holiday-request
```

Export the first page of a diagram as a PNG:

```
POST https://api.example.com/v1/diagrams/holiday-request/export
Content-Type: application/json

{
  "format": "png",
  "page": 1
}
```

For all parameters, responses, and error codes, see the **[[full API documentation on SwaggerHub](https://claude.ai/chat/SWAGGERHUB-LINK)](SWAGGERHUB-LINK)**.

## Related topics

- [[Export Formats]]
- [[How to Export a Diagram]]