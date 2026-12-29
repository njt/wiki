# Majorsilence Reporting — Open-Source .NET RDL Engine

Majorsilence Reporting is an Apache 2.0 RDL engine for .NET 8/10: parse an RDL XML file, fetch data once from SQL/JSON/C# objects, and render to PDF, Excel, HTML, CSV, and more — as a plain NuGet package that runs cross-platform where Crystal Reports and SSRS require Windows and commercial licenses.

---

The landing page is structured as a direct competitive strike. The API surface is three lines:

```csharp
var parser = new RDLParser(rdlXml);
using var report = await parser.Parse();
await report.RunGetData();
await report.RunRender(ofs, OutputPresentationType.PDF);
```

One data fetch, many render targets. Data sources span the usual SQL suspects plus JSON files and in-memory C# records injected via `SetData()` — the last is the interesting one, since it lets you report over application objects with no database at all. Barcode support (QR, Code 128, Data Matrix, Aztec, PDF417…) ships as Custom Report Items backed by ZXing.Net, and a cross-platform drag-and-drop designer (27.x alpha) plus an embeddable web designer cover authoring.

The comparison table is the honest core of the page: against Crystal Reports (proprietary binary `.rpt`, .NET Framework only, Windows only, per-seat) and SSRS (open RDL but requires SQL Server and a dedicated Windows report server), the differentiator is *deployment shape*, not feature count. A NuGet package versus a report server is an architectural decision, not a checkbox. Migration is the wedge: SSRS's use of the same open RDL format means many reports render unmodified.

Key themes: #tool #concept #pattern

## Opinion

This is a niche but genuine kind of open source: the unglamorous dependency that replaces a licensing negotiation. The RDL-standard bet is smart — compatibility with SSRS's format makes migration a downgrade-in-place rather than a rewrite, which is how you actually displace an incumbent in enterprise reporting. What the page doesn't say is anything about performance, pagination fidelity, or how "straightforward tabular reports migrate cleanly" hides the edge cases; a landing page selling a migration path is not the place to learn where it breaks. Still, "your reports are version-controlled XML and your render is a NuGet package in a Linux container" is a materially better default than a Windows report server, and the project knowing that — leading with it — is the tell of a well-aimed tool.

## Related pages

- [[Document Generation in .NET]] — strengthens that page's taxonomy with a fifth option it doesn't cover: a full open RDL rendering engine, the closest .NET equivalent to "template-based with editor" that is actually free and cross-platform.
- [[TX Text Control AI — Private AI for Document Workflows]] — a useful contrast in the same .NET document space: Text Control is commercial and AI-oriented, while Majorsilence is Apache 2.0 and unapologetically deterministic reporting; together they bracket the build-vs-buy line.
- [[Stop Treating .NET Upgrades as Projects]] — nuances it: a library supporting .NET 8 *and* 10 out of the box is exactly the kind of compatibility surface that makes upgrades permanent capability rather than project-shaped pain.
- [[pdf-inspector]] — complicates the output side: Majorsilence renders PDFs, pdf-inspector classifies and extracts them; the two are opposite ends of the same PDF pipeline.

---
*Sources: [[raw/reporting-majorsilence-com]], [[summary/reporting-majorsilence-com]]*
*Last updated: 2026-12-29*
