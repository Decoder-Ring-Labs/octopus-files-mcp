# The Octopus Files: search declassified documents from Claude, ChatGPT or Cursor

A free, read-only MCP server that searches the text of declassified government records and cites the source file, with the page where there is one. No account or key.

**Endpoint:** `https://mcp.theoctopusfiles.com/mcp` (Streamable HTTP, no sign-in)

## What it searches

| Collection | Records |
| --- | ---: |
| [Pentagon PURSUE UAP releases 01-09](https://theoctopusfiles.com/cabinets/uap/) | 447 |
| [UAP records from the Presidential Libraries](https://theoctopusfiles.com/cabinets/presidential-uap/) | 3,923 |
| [Canada's Project Second Storey UFO files](https://theoctopusfiles.com/cabinets/second-storey/) | 139 |
| [Jimmy Hoffa FBI file](https://theoctopusfiles.com/cabinets/hoffa/) | 756 |
| [Black Dahlia case files](https://theoctopusfiles.com/cabinets/black-dahlia/) | 354 |

5,619 records as of December 2026. Search is by keyword, with `AND`, `OR`, `NOT` and exact phrases.

## Connect

**Claude Code**

```bash
claude mcp add --transport http octopus-files-open https://mcp.theoctopusfiles.com/mcp
```

**Claude, ChatGPT and Cursor:** follow the links on the [setup page](https://mcp.theoctopusfiles.com/connect).

**Clients that take an `mcpServers` config**

```json
{
  "mcpServers": {
    "octopus-files-open": {
      "type": "http",
      "url": "https://mcp.theoctopusfiles.com/mcp"
    }
  }
}
```

VS Code, Cline and some others use different keys. The [setup page](https://mcp.theoctopusfiles.com/connect) has the settings for each.

## Try it

> Use The Octopus Files to search Pentagon PURSUE for pilot AND radar. What did pilots report, and what did radar show? Cite the source and page for each claim.

> Use The Octopus Files to search the Jimmy Hoffa FBI files for "Anthony Giacalone". Quote the first match and cite the PDF filename and page number.

## Tools

| Tool | What it does |
| --- | --- |
| `search_records` | Searches the five collections by keyword |
| `get_page` | Reads one page of a record, up to 8,000 characters a call |
| `list_datasets` | Lists the collections and their record counts |
| `get_ocr_audit` | Returns our audit of 64,999 official government PDF pages |
| `ping` | Checks the connection |

All five are read-only.

## Limits

- 1,000 free calls an hour for each internet connection.
- Keyword search over text only. Original scans, the other cabinets (CIA CREST, JFK, RFK, MLK and more) and Ask Octopus, which answers plain-English questions, need an approved account at [theoctopusfiles.com](https://theoctopusfiles.com/#request). It is free during alpha, and public accounts are planned for January 2027.
- Much of the text was read from old scans and can contain errors. Some Pentagon pages with no text carry an image description written by an AI model, and are labelled that way.

## Links

- [Search in your browser](https://mcp.theoctopusfiles.com/preview), no setup
- [Official MCP Registry](https://registry.modelcontextprotocol.io/) entry: `com.theoctopusfiles/open-datasets`
- [Glama listing](https://glama.ai/mcp/connectors/com.theoctopusfiles/open-datasets)
- Bulk downloads, for these three collections only: [Jimmy Hoffa](https://github.com/Decoder-Ring-Labs/jimmy-hoffa-fbi-index), [Project Second Storey](https://github.com/Decoder-Ring-Labs/canada-project-second-storey-ufo-index), [Black Dahlia](https://github.com/Decoder-Ring-Labs/black-dahlia-case-files-index)

This repository holds setup instructions only. It contains no archive records and no server code.

Made by Decoder Ring Labs, LLC.
