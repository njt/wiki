---
url: https://reporting.majorsilence.com/
title: "Majorsilence Reporting — C# in. Reports out."
author: Majorsilence (Peter Marshall)
date_fetched: 2026-12-29
date_published: unknown
topics:
  - developer-tools
---

The project landing page for Majorsilence Reporting, an Apache 2.0 open-source RDL (Report Definition Language) engine for .NET 8 and 10. It renders reports to PDF, Excel (xlsx), HTML, CSV, RTF, and XML from a single data fetch, pulling from SQL Server, PostgreSQL, MySQL, SQLite, Firebird, JSON, XML, or C# objects injected directly via `SetData()`.

The pitch is deployment shape: it's a NuGet package that runs anywhere .NET runs — Linux, macOS, Windows, Docker — versus Crystal Reports (Windows-only, .NET Framework, per-seat licensing) and SSRS (requires SQL Server and a dedicated Windows server). Because it speaks the open RDL XML format, SSRS reports often render unmodified; Crystal `.rpt` files need conversion, though simple tabular reports migrate cleanly.

Feature surface: ten built-in barcode/QR types via ZXing.Net as Custom Report Items, a drag-and-drop visual designer for Windows/macOS/Linux (27.x alpha), and a web designer for embedding report authoring in browser apps. The usage model is deliberately simple — `RdlEngineConfigInit()` once, then `RDLParser.Parse()` → `RunGetData()` → `RunRender()` per output format, with dynamic connection strings overridable at runtime without editing the RDL file.
