# Integration Path — Rev 0

A small tool that lists the higher assemblies (racks, consoles) involved in each interface.

## How to use
1. Open the app and click **Download the template**.
2. Fill in the tabs:
   - **Systems:** SWBS number and system name.
   - **Higher Assemblies:** each higher assembly and its involved SWBS numbers. Separate them with commas, or use one row per SWBS. Repeated higher assembly rows are merged.
3. On **Interfaces**, fill in System A and System B. Leave column 3 empty. You can type a SWBS number or a system name.
4. Click **Open filled workbook** (or drag the file in).
5. Click **Download completed workbook**.

## Rules
- A higher assembly is listed if it involves System A **or** System B.
- Column 3 is sorted (Rack 2 before Rack 10), comma separated, with no repeats.
- The Interfaces rows keep their exact order, blank rows included, so the result can be pasted straight into another sheet.
- Every other tab and cell comes back unchanged.
- SWBS numbers can be written 420.12, 420-12, 420 12 or 42012; they all match. 420.1 is read as 420.10 (Excel drops the zero) and 436 as 436.00. Text or number cells both work.
- SWBS numbers that aren't on the Systems tab are listed under "things to check". The results are still made.
- The file is read in the browser and never uploaded.

## Files
- `index.html` — the whole app (no outside libraries).
- `README.md` — this file.
