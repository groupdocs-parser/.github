<h1 align="center">GroupDocs.Parser</h1>

<h3 align="center">Document Parsing API for 65+ Document, Email, Archive and Image Formats</h3>

<p align="center">
  <strong>GroupDocs.Parser</strong> is an on-premise document-parsing API that extracts text, formatted text (HTML, Markdown), tables, images, metadata, barcodes, hyperlinks, annotations and the table of contents from PDF, Word, Excel, PowerPoint, email, eBook, archive and image files - with OCR for scanned pages and template-based extraction of structured fields. SDKs for .NET, Java, Node.js and Python.
</p>

[![Product Page](https://img.shields.io/badge/Product%20Page-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.com/parser/)
[![Docs](https://img.shields.io/badge/Docs-2865E0?style=for-the-badge&logo=Hugo&logoColor=white)](https://docs.groupdocs.com/parser/)
[![Demos](https://img.shields.io/badge/Demos-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.app/parser/family)
[![API](https://img.shields.io/badge/API-2865E0?style=for-the-badge&logo=html5&logoColor=white)](https://reference.groupdocs.com/parser/)
[![Blog](https://img.shields.io/badge/Blog-2865E0?style=for-the-badge&logo=WordPress&logoColor=white)](https://blog.groupdocs.com/category/parser/)
[![Search](https://img.shields.io/badge/Search-2865E0?style=for-the-badge&logo=searchengin&logoColor=white)](https://search.groupdocs.com/)
[![Support](https://img.shields.io/badge/Support-2865E0?style=for-the-badge&logo=Discourse&logoColor=white)](https://forum.groupdocs.com/c/parser)
[![Temp License](https://img.shields.io/badge/Temp%20License-2865E0?style=for-the-badge&logo=rocket&logoColor=white)](https://purchase.groupdocs.com/temporary-license)

## Latest Parser News & Updates
* **NEW:** GroupDocs.Parser for Python via .NET 26.10: engine 26.8 with the .NET 10 runtime embedded, Python 3.5 - 3.14 on Windows, Linux and macOS (Intel and Apple Silicon), annotation extraction, OCR for Arabic and Korean, and a `groupdocs-parser` command line. Install it with `pip install groupdocs-parser-net` from [PyPI](https://pypi.org/project/groupdocs-parser-net/26.10.0/). [Release notes](https://releases.groupdocs.com/parser/python-net/release-notes/).
* Published [GroupDocs.Parser 26.10](https://www.nuget.org/packages/GroupDocs.Parser/) for .NET on NuGet: a .NET Framework 4.8 build, external resources no longer loaded by default, and fixes for text extraction from some PDF and EML files. [Release notes](https://releases.groupdocs.com/parser/net/release-notes/).
* The [GroupDocs.Parser MCP server](https://github.com/groupdocs-parser/GroupDocs.Parser.Mcp) lets AI agents extract text, tables, images, metadata and barcodes **locally**, from a Docker image. [Get started](https://products.groupdocs.com/parser/mcp/).

## Supported Platforms & Repository Groups

### .NET Document Parsing (C#, ASP.NET, WinForms)
Extract text, tables, images and data from documents on .NET Framework 4.6.2+ and .NET 6, 8 and 10.
* **[GroupDocs.Parser-for-.NET](https://github.com/groupdocs-parser/GroupDocs.Parser-for-.NET)**: Core API examples for text, metadata, table, image and template-based extraction.
* **[Extract Annotations from PDF](https://github.com/groupdocs-parser/extract-annotations-from-pdf-using-groupdocs-parser-dotnet)** and **[PDF Table Extraction](https://github.com/groupdocs-parser/Pdf-tables-extraction-using-groupdocs-parser)**: use-case samples.

```csharp
using System;
using GroupDocs.Parser;

// Extract the text of a PDF
using (Parser parser = new Parser("document.pdf"))
using (var reader = parser.GetText())
{
    // GetText returns null when the format does not support text extraction
    Console.WriteLine(reader == null ? "Text extraction isn't supported" : reader.ReadToEnd());
}
```

### Java Document Parsing (Maven, Spring)
Native Java library for text, table, image and structured-data extraction.
* **[GroupDocs.Parser-for-Java](https://github.com/groupdocs-parser/GroupDocs.Parser-for-Java)**: Java examples; the package `com.groupdocs:groupdocs-parser` comes from the [GroupDocs Maven repository](https://releases.groupdocs.com/java/repo/).
* **[Spring AI Document Reader](https://github.com/groupdocs-parser/spring-ai-document-reader-using-groupdocs-parser-java)** and **[Document to Markdown RAG Chunks](https://github.com/groupdocs-parser/document-to-markdown-rag-chunks-java)**: use-case samples for AI pipelines.

```java
import com.groupdocs.parser.Parser;
import com.groupdocs.parser.data.TextReader;

// Extract the text of a PDF
try (Parser parser = new Parser("document.pdf");
     TextReader reader = parser.getText()) {
    // getText returns null when the format does not support text extraction
    System.out.println(reader == null ? "Text extraction isn't supported" : reader.readToEnd());
}
```

### Node.js Document Parsing (Node.js via Java)
Add document parsing to Node.js services and scripts with the Java engine: `npm install @groupdocs/groupdocs.parser`.
* [Documentation](https://docs.groupdocs.com/parser/nodejs-java/) | [Release Notes](https://releases.groupdocs.com/parser/nodejs-java/release-notes/)

```javascript
const groupdocs = require('@groupdocs/groupdocs.parser');

// Extract the text of a PDF
const parser = new groupdocs.Parser('document.pdf');
const reader = parser.getText();
// getText returns null when the format does not support text extraction
console.log(reader === null ? "Text extraction isn't supported" : reader.readToEnd());
if (reader !== null) reader.close();
parser.close();
```

### Python Document Parsing (Python via .NET)
A self-contained Python package with the .NET runtime embedded: `pip install groupdocs-parser-net`, Python 3.5 - 3.14.
* **[GroupDocs.Parser-for-Python-via-.NET](https://github.com/groupdocs-parser/GroupDocs.Parser-for-Python-via-.NET)**: Runnable examples for every documented scenario, with a Dockerfile.
* [PyPI](https://pypi.org/project/groupdocs-parser-net/) | [Docs](https://docs.groupdocs.com/parser/python-net/) | [API Reference](https://reference.groupdocs.com/parser/python-net/) | [Release Notes](https://releases.groupdocs.com/parser/python-net/release-notes/)

```python
from groupdocs.parser import Parser

# Extract the text of a PDF
with Parser("document.pdf") as parser:
    # get_text returns None when the format does not support text extraction
    text = parser.get_text()
    print(text if text is not None else "Text extraction isn't supported")
```

### MCP Server for AI Agents (Claude, Cursor, Copilot)
Let AI agents read documents through the GroupDocs engine, **locally over MCP**: no uploads, works in evaluation mode out of the box and with your existing license.
* **[GroupDocs.Parser.Mcp](https://github.com/groupdocs-parser/GroupDocs.Parser.Mcp)**: The MCP server: extract text, tables, images, metadata and barcodes, and read document info.
* **[GroupDocs.Mcp.Installer](https://github.com/groupdocs/GroupDocs.Mcp.Installer)**: Cross-platform installer with per-client registration (Claude Desktop, Claude Code, VS Code, Cursor and more).
* **[GroupDocs.Parser.Mcp.Tests](https://github.com/groupdocs-parser/GroupDocs.Parser.Mcp.Tests)**: Integration suite that verifies every published release.

```bash
# Install and run in one command (.NET 10; one package per platform), then ask your agent:
dnx GroupDocs.Parser.Mcp --yes
# or the Docker image (linux/amd64 and linux/arm64):
docker run --rm -i -v $(pwd)/documents:/data ghcr.io/groupdocs-parser/parser-net-mcp:latest
```

> "Pull the line items table out of invoice.pdf as Markdown."
> "Are there any QR codes in shipping-label.png? If so, what do they decode to?"

[Product page](https://products.groupdocs.com/parser/mcp/) | [MCP documentation](https://docs.groupdocs.com/parser/mcp/) | [NuGet](https://www.nuget.org/packages/GroupDocs.Parser.Mcp) | [Docker](https://github.com/orgs/groupdocs-parser/packages/container/package/parser-net-mcp) | [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.groupdocs-parser/groupdocs-parser-mcp) | [All GroupDocs MCP servers](https://docs.groupdocs.com/total/mcp/servers/)

## Business Use-Cases
- **Invoice and receipt data extraction:** pull totals, dates, vendors and line items with templates.
- **Email and attachment parsing:** extract headers, bodies, attachments and metadata from MSG, EML, PST and OST.
- **Search indexing and RAG ingestion:** turn mixed document collections into plain text, Markdown and tables.
- **Contract review:** read the comments and notes reviewers left, and the clauses around them.
- **PDF table extraction:** pull line items and financial tables out of PDFs.

## API Key Features & Benefits
- 65+ formats: PDF, Word (DOC, DOCX, RTF, ODT and templates), Excel (XLS, XLSX, XLSB, ODS, CSV, TSV and templates), PowerPoint (PPT, PPTX, ODP and shows), email (EML, EMLX, MSG, PST, OST), eBooks (EPUB, FB2, MOBI, AZW3, CHM), web (HTML, XHTML, MHTML), OneNote, Markdown, archives (ZIP, RAR, 7Z, TAR, GZ, BZ2) and images (PNG, JPG, BMP, GIF, TIFF, JPEG 2000).
- Plain and formatted text (HTML, Markdown), page by page or whole document.
- Tables, images, hyperlinks, barcodes, annotations, metadata and the table of contents.
- OCR for scanned pages and images, including Arabic and Korean.
- Template-based extraction of fields and tables; PDF form data.
- Containers: archive entries, email attachments and PDF portfolios.
- Text search with regular expressions, page-area extraction and page previews.

## Getting Started
- .NET: `dotnet add package GroupDocs.Parser`
- Java: add `com.groupdocs:groupdocs-parser` from the GroupDocs repository, `https://releases.groupdocs.com/java/repo/`
- Node.js: `npm install @groupdocs/groupdocs.parser`
- Python: `pip install groupdocs-parser-net`
- Run the sample projects from the repositories above to extract text, tables, images and metadata.

## Technical Support & Resources
- Documentation and tutorials: https://docs.groupdocs.com/parser/
- Free support forum: https://forum.groupdocs.com/c/parser
- Temporary license for full-feature evaluation: https://purchase.groupdocs.com/temporary-license

## Tags

`groupdocs-parser` `document-parser` `pdf-parser` `text-extraction` `data-extraction` `table-extraction` `metadata-parser` `email-parser` `ocr` `template-based-parsing` `content-ingestion` `rag` `python` `mcp` `mcp-server` `ai-agents`
