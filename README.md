# Aafiyat Family Clinic – Lab Report

A web page for filling in and printing laboratory reports on A4 paper. There is nothing to install.

> **Before using it for patients:** the normal ranges are typical values and have **not yet been approved** by a pathologist. Print `reference_ranges_for_approval.html`, have it checked and signed, and correct the report if needed.

## Files

| File | Purpose |
|---|---|
| `clinic_lab_report.html` | The lab report. Staff use this every day. |
| `reference_ranges_for_approval.html` | One-page list of all normal ranges for the pathologist to sign. |
| `logo.png` | Master copy of the clinic logo. The report has its own copy inside. |

## Make a report

1. Open `clinic_lab_report.html` in an up-to-date Chrome or Edge. Internet is needed for the page's styling and fonts.
2. Click **New Patient**.
3. Choose the test from **Presets**.
4. Fill in the patient's details. Always enter **Age / Sex**, because the ranges and flags depend on it.
5. Enter the results, using the quick buttons where they appear.
6. Check every result, range and flag.
7. Click **Print / Save PDF**, then have the report signed.

**Reports are not saved.** Refreshing or closing the page clears everything, so print the report or save it as a PDF first.

## How to type Age / Sex

| Patient | Type |
|---|---|
| Adult | `30 Y / M` or `30 Y / F` |
| Child | `5 Y / F` |
| Baby | `8 months / M` |
| Newborn | `5 days / M` |

Do not type `30 M`. It could mean 30 months or a 30-year-old man, so it is not accepted as an age.

## Tests

| Preset | Sample shown | How to enter results |
|---|---|---|
| CBC | Whole Blood (EDTA) | Type the values |
| Blood Sugar / HbA1c | Blood (Fluoride / EDTA) | Type the values |
| Lipid Profile | Serum (Fasting) | Type the values |
| Urine R/E | Urine | Type the values |
| MP (Malaria) | Whole Blood (EDTA) | Click the result |
| Dengue | Serum | **All negative**, then click any positive test |
| Typhoid (Typhidot) | Serum | **All negative**, then click any positive test |
| Typhoid (Widal) | Serum | Click the titre for O and for H |
| Hepatitis B & C | Serum | **Both negative**, then click any positive test |
| H. pylori (Stool) | Stool | Click Negative or Positive |
| H. pylori (Blood) | Serum | Click Negative or Positive |
| Blank Report | Empty | Type everything, including ranges and flags |

- Click a positive button again to undo it (Dengue, Typhidot and Hepatitis).
- If a test was not done, remove its row with **×**.
- Click the sample type to change it if your kit uses something else.
- Use **+ Add Row** for an extra test. Type its range, then check its flag.

## Flags

- Flags are set automatically by comparing the result with the range shown.
- **—** means no flag has been set. Check the result and choose one yourself if needed.
- You can change any flag. Your choice stays until that test's result or range changes.
- A range you type yourself stays even if you change Age / Sex later, so check it again.
- The ranges do not cover pregnancy. Type the correct range or set the flag yourself.
- Some ranges for young children are blank on purpose. Use your lab's range or ask the doctor.

Flags are only a help. A qualified person must check every report before it is signed.

## Follow-up notes

Some results add a short note to **Clinical Notes / Comments**. Untick **Print the follow-up note** to leave it out. The box is ticked again for each new patient or test.

| Test | Note appears when |
|---|---|
| Malaria, Dengue, Typhoid | The result is negative |
| Hepatitis B & C | Any result is positive |
| H. pylori (Stool) | The result is negative |
| H. pylori (Blood) | The result is positive |

You can also type your own notes. The box grows to fit them.

## Printing

- Use **A4** paper, portrait, at 100% scale.
- **Ink saver** ticked gives a light design for printing. Unticked gives full colour, which suits PDFs.
- Long reports continue on a second page with the patient's name, Lab / Ref number and page number.
- Print the approval sheet in **landscape**.

## Patient privacy

- The page does not save patient details or send them anywhere.
- Printed reports and saved PDFs contain private information. Store them safely and share them only with the patient or someone they have agreed to.
- Do not keep patient PDFs in this folder, especially if it is shared or uploaded online.

## If something looks wrong

| Problem | What to do |
|---|---|
| The page looks plain or broken | Check the internet connection, then refresh |
| Flags stay "—" | Check Age / Sex, and that the test has a range |
| A new change does not appear | Refresh the page (save or print your report first) |
| Colours do not print | Turn on **Background graphics** in the print window |
| Patient and page number missing on long reports | Update Chrome or Edge |

## Changing ranges

Changing a range on the page affects only the current report. To change it permanently, edit `clinic_lab_report.html`, update the approval sheet to match, and have the sheet signed again.
