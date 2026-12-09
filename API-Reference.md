## Summary
 
This page describes a **fictional Diagram API** that lets developers get a diagram and export it from their own apps. It was created for this documentation project to show how such an API could be documented. It is **not** an official draw.io API.
 
**[Open the full API documentation in Swagger UI](https://ashnaayaz.github.io/drawio-user-guide/)**
 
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
 
For all parameters, responses, and error codes, see the **[full API documentation in Swagger UI](https://ashnaayaz.github.io/drawio-user-guide/)**.
 
## Related topics
 
- [[Export Formats]]
- [[How to Export a Diagram]]
 