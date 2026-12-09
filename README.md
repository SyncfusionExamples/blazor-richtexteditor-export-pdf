# Blazor Rich Text Editor - Export to PDF

A Blazor sample demonstrating how to export Rich Text Editor content to a downloadable PDF.

## Project Overview

This sample shows how to capture HTML content from the [Blazor Rich Text Editor](https://www.syncfusion.com/rich-text-editor-sdk/blazor-rich-text-editor) and convert it to a PDF for download. The example demonstrates calling an export service (server-side or client-side) that renders the editor content to PDF and returns the file to the browser.

## Features

- **PDF export support** - Demonstrates how to export Rich Text Editor content as a PDF document.
- **Rich content preservation** - Retains text formatting, headings, lists, tables, and other content elements during PDF export.
- **Document generation** - Converts editor content into a portable PDF format suitable for sharing, printing, and archiving.
- **One-click export** - Allows users to generate and download PDF files directly from the Rich Text Editor.
- **Formatted output** - Preserves the visual structure and styling of the source content in the exported document.
- **Cross-platform compatibility** - Produces PDF files that can be viewed consistently across different devices and operating systems.
- **Content sharing and Distribution** - Simplifies the process of distributing reports, articles, and business documents in a widely accepted format.
- **Custom export workflow** - Demonstrates how to integrate PDF export functionality into content authoring and document management applications.
- **Syncfusion Rich Text Editor integration** - Showcases PDF export capabilities using the Syncfusion Blazor Rich Text Editor component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`BlazorRichTextEditorToPDF.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `BlazorRichTextEditorToPDF.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Usage

Open the running sample in your browser, enter or paste content into the Rich Text Editor, and click the export button. The sample converts the editor HTML to PDF and triggers a file download.

## Troubleshooting

- Ensure NuGet packages are restored and the project builds before running.
- If export fails, check browser console and server logs for errors and confirm any required licenses are configured.

## Support

This sample is provided for demonstration purposes. For issues, open an issue in the repository.

## See also

- [Online examples](https://blazor.syncfusion.com/demos/rich-text-editor/export-word?theme=fluent2)
- [Documentation](https://help.syncfusion.com/rich-text-editor-sdk/blazor/rich-text-editor/import-export#export-to-pdf--microsoft-word)
