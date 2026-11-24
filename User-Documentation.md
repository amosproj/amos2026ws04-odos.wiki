# ODOS User Documentation
**Sprint 06 · Issue #58 · 24 November 2026**
Version basis: main, commit `618da27` (23 November 2026).

## 1. Introduction

ODOS (Ontology-Driven Operating System) helps users upload, process and review German and EU legal documents. It identifies legal structures such as sections, articles and paragraphs and connects recognized text to its location in the original PDF.

This guide is intended for end users and stakeholders. No programming knowledge is needed once the application is running. The current release supports document review and structured data export, not automatic legal compliance decisions.

## 2. Getting started

If ODOS is already running on your computer, open **http://localhost:5173** in your browser. The **Your documents** workspace should appear.

For first-time local setup, install and start Docker Desktop (Linux containers; WSL 2 on Windows). Obtain the project repository, open its root folder (the folder containing `compose.yaml`) in a terminal, copy `.env.example` to `.env` and replace `POSTGRES_PASSWORD` with a local password. Do not share or commit this file.

Run `docker compose up --build` from the project folder. Once startup finishes, open the browser address above. The first startup requires internet access and may take time. If needed, ask the person who provided the installation for help with initial setup.

For later sessions, run `docker compose up -d`. To stop ODOS while retaining stored documents, run `docker compose down`. Do not add `--volumes`, which deletes stored data.

## Quick workflow

Choose PDF → Process document → Review legal structure → Download Legal JSON → Back to documents.

## 3. User interface overview

The workspace has two navigation links: **Documents** takes you to the document library; **Processing** takes you to the upload area. Both are on the same page.

![ODOS workspace with numbered controls](workspace.png)
Figure 1. ODOS workspace during processing. (1) PDF selection, (2) processing controls and status, (3) document library, (4) saved document actions. Screenshot from the repository’s sprint-05 build-process video (06:05), cropped and annotated; earlier recording, not a new live test.

## 4. Uploading a document

1. Click **Choose a PDF or drop it here**, or drag a PDF onto the upload area.

2. Check the displayed filename and file size. Click the upload area again to select a different file if necessary.

3. Click **Process document** to begin. Only one document can be processed or opened at a time in the workspace.

Use a non-empty PDF containing supported German or EU legislation. The default maximum upload size is 50 MB. Other file formats are not accepted.

## 5. Document processing

After clicking **Process document**, ODOS displays the current stage. Typical messages include **Uploading document…**, **Waiting for processing to start…**, **Starting analysis…**, **Analyzing document structure…** and **Preparing structured legal data…**.

Keep the page open. Large documents and the first extraction may take longer; the progress bar indicates activity, not a percentage. On success, ODOS opens the results automatically and displays **Completed**.

## 6. Viewing and downloading results

**Legal structure and source text**

1. In the results view, the original PDF appears on the left and the **Legal structure** tab on the right.

2. Expand or collapse entries individually, or use **Expand all** / **Collapse all**. Use **Search text…** to find relevant content.

3. Select a legal element. ODOS navigates to its first source page and highlights the corresponding text when source information is available. The details show the extracted text, source pages and identifiers. Click a page link to inspect another source page.

4. Use the PDF page arrows or page-number field to navigate; use + / − to zoom and the fit button to reset. Drag the divider to resize the panels.

**Exporting structured data**

1. Open **Artifacts** and choose **Custom Legal JSON**. This is a machine-readable representation of the recognized document.

2. Switch between **Selected element** and **Full document**. If no matching element is selected, the Legal JSON preview shows the full document.

3. Click **Download** to save the complete Legal JSON file, even when the preview shows only a selected element.

4. Optionally expand **Docling Raw JSON anzeigen / ausblenden** to inspect the raw extraction data. Rule JSON is only shown when a compatible rule artifact exists; normal processing does not generate it yet.

**Managing saved documents**

Click **Back to documents** to return to the library. With the default Docker setup, processed documents and results are retained across restarts.

Use **Search documents…** to filter by filename and the refresh icon to update the list. Click a completed filename to reopen its saved result without reprocessing. The library displays status and upload date; repeated filenames are marked **Latest upload** or **Earlier upload** (based on upload time, not document content).

To remove a finished document, click its trash icon and then **Delete document**. Choose **Cancel** to keep it. Deletion permanently removes the stored PDF and extracted data. Queued or processing jobs cannot be deleted.

## 7. Troubleshooting

**Application does not open / backend not reachable:** Check that Docker Desktop and the ODOS stack are running; reopen the browser address. If the problem persists, contact the project maintainer.

**This file can’t be processed:** Select a valid, non-empty PDF within the configured size limit.

**Document type not recognized / Not recognized:** Try a supported German or EU legal PDF. An unsupported document has no result to open.

**Processing failed / Failed:** Read the error message and use **Try again** when offered. If repeated, share the error with the maintainer.

**Library fails to load:** Use **Try again** or refresh. Only completed documents can be reopened. A stopped processing job may appear as Failed after restart.

## 8. Current limitations

ODOS does not recognize every legal layout. Extraction, hierarchy and highlights can be incomplete or approximate. Compare the output with the original PDF before relying on it.

Automatic Rule JSON extraction and automated compliance evaluation are not available in this user workflow. The current Docker setup is local, not a public hosted service. Without database persistence, the library may be empty and temporary results may be removed when leaving the result view.
