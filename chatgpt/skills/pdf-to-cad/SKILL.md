---
name: pdf-to-cad
description: Converts a PDF drawing to an editable DWG or DXF file with Aginera. Use when someone wants a PDF, scanned plan or drawing image turned into CAD, for example "convert this PDF to DWG", "PDF to DXF", "PDF to AutoCAD", "make this floor plan editable", "vectorize this drawing" or "I only have a PDF of the plan and need CAD". Not for exporting CAD to PDF.
---

# PDF to CAD

Turn the user's PDF drawing into a DWG or DXF they can open and edit. Use the
Aginera tools for the conversion. Do not write your own converter or redraw
the plan from a picture of the page: the lines would not match the PDF.

If the Aginera tools are missing or ask for sign-in, tell the user to connect
Aginera in the app's settings, then continue.

## 1. Get the drawing into Aginera

- **Attached in the chat, or a public HTTPS, Google Drive or Dropbox link:**
  find or create a project (`search_projects`, `create_project`), then call
  `add_document` with the file or the link.
- **On their computer:** call `get_upload_link` and ask them in one line to
  upload the drawing there.
- **Already in Aginera:** `search_projects`, then `list_documents`.

Poll `get_document` until the status is `ready`. If it is `failed`, give the
reason and stop.

## 2. Check the drawing

Call `check_cad_conversion`. It converts nothing. Tell the user, in two or
three lines, whether the drawing converts, how many sheets it has, whether it
is a scan, and which formats their account can download. Scans are traced from
pixels, so lines and text need a closer check than those from a vector PDF.

If it does not convert, give the returned reason and suggest a cleaner,
straight scan at 150 to 300 dpi, or the original CAD file from whoever drew it.

If it converts but no download format is listed, say that this account can view
the CAD in Aginera but not download it here, and stop. Do not discuss prices or
send the user to a payment page.

## 3. Choose the format

Use the format the user named, if the account can download it. Otherwise:

- **DWG** for AutoCAD and for sending to consultants who work in it.
- **DXF** for Fusion, laser or CNC software, and most other CAD programs.

## 4. Convert

Call `create_cad_file` with the format. Large sets can take several minutes. If
the tool says the drawing is still converting, tell the user and call it again
in two or three minutes. Give the user the download link and say when it
expires.

## 5. Check the scale before anyone uses it

Do this every time. When Aginera can read the scale on a sheet, the CAD file
comes out at real size. When the PDF prints no scale, it comes out at the size
of the printed page, so a 3 ft door can measure about 23 mm. Details drawn at a
different scale on the same sheet can also be off.

1. Pick one length that is known: a written dimension, or a door width.
2. Measure it in the CAD file. If you can download and read the file yourself,
   do so and report both numbers. Check the file's units first (they are
   usually millimetres). Otherwise ask the user to measure it (`DIST` in
   AutoCAD).
3. If the numbers differ, give the factor: real length ÷ measured length, both
   in the file's units. The user applies it with `SCALE` to that sheet.

If nobody has measured it, say the scale is unchecked. Never say it was
verified when it was not.

Then offer one next step that fits the drawing, such as a quantity takeoff
or adding MEP work to the plan. Ask before anything that costs credits.

## Limits to be honest about

- The result is lines, arcs, hatches and text, not intelligent objects. Walls
  are not Revit walls, and tolerance symbols on part prints carry no CAD meaning.
- Lettering that the PDF stores as shapes comes across as shapes, so it looks
  right but cannot be edited as text.
- The PDF stays the document of record.
- A 3D solid of a single part is a different job (`create_cad_model`).
