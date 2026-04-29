# Development Plan – Phase 6: Notion & n8n Integration

## Objective
Push meeting artifacts to Notion via MCP server and allow n8n to consume chat API.

## Tasks
1. **Notion MCP webhook client**  
   - Markdown page creation under aiNoteTaker hierarchy.
2. **n8n credentials docs & example workflow**  
   - HTTP Request node hitting `/chat`; demo question and JSON response.
3. **Retry & failure logging**.
4. **Acceptance Criteria**  
   - After meeting pipeline run, Notion page appears with summary + actions.
   - n8n demo workflow returns answer string for sample question.

## Prompt Template
```
Code Notion push + n8n workflow per developmentPlanPhase6.md.
```
