# PDF to CAD by Aginera

Convert PDF drawings to editable **DWG** or **DXF** without leaving Claude or ChatGPT.

Ask in plain words:

- "Convert this PDF floor plan to DWG."
- "I need this drawing as a DXF for Fusion."
- "We only have a scan of this plan. Can you make it editable?"

Claude opens an upload box for your drawing, checks for free whether it
converts, tells you the price for your account, and returns a download link.

## What it works on

Floor plans and architectural, structural, MEP, civil and facility drawings.
Lines in vector PDFs are converted directly. Clean, straight scans are traced
from the image, and need a closer check afterwards. The output is lines, arcs,
hatches and text, not Revit or BIM objects.

Always check one known dimension before you use the file. A PDF with no printed
scale converts at page size and needs scaling once in your CAD program. Claude
walks you through it.

## Install

In Claude Code:

```
/plugin marketplace add kkfromus/aginera-pdf-to-cad
/plugin install aginera-pdf-to-cad@aginera-cad
```

The first time Claude uses it, you sign in to Aginera or create an account.

## Cost

Checking, converting and viewing are free. On free accounts, downloading the
DWG and DXF is a one-time purchase per drawing. Paid plans include it. Claude
shows the price and asks first, and only you can complete a checkout.

## What it connects to and sends

The plugin contains one skill and one connector, the Aginera MCP server at
`https://mcp.aginera.ai/mcp`. It runs no code on your computer and has no API
keys. Drawings you upload are stored in your Aginera account and processed by
Aginera to make the CAD files. Privacy policy: https://aginera.ai/privacy

## In this repository

- `claude/` is the Claude plugin.
- `chatgpt/` is the package for the Aginera plugin in ChatGPT.

## Related

[Aginera for Manufacturing](https://github.com/kkfromus/aginera-for-manufacturing)
adds takeoffs, quoting and 3D part models for manufacturers.

## Support

support@aginera.ai · https://aginera.ai/tools/pdf-to-cad
