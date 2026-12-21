---
name: excel-import
description: Upload and parse Excel worksheets into Syncfusion React Data Grid records, including generated columns from imported fields. Load when importing workbook data rather than exporting grid data.
---

# Excel Import

Use this reference to upload an Excel workbook, parse its first worksheet, and bind its records to the Syncfusion React Data Grid. This guidance applies to the Data Grid.

## Parse and bind a workbook

The documented workflow uses `FileUpload` from `@syncfusion/react-inputs` and the `xlsx-format` package:

1. Read the selected file as an `ArrayBuffer`.
2. Parse it with `read`.
3. Select a worksheet from `workbook.SheetNames`.
4. Convert the worksheet to records with `sheetToJson`.
5. Set the resulting records as the grid `dataSource`.

```tsx
import { useState } from 'react';
import { read, sheetToJson } from 'xlsx-format';
import { Grid } from '@syncfusion/react-grid';
import { BrowseButton, FileUpload, SelectEvent } from '@syncfusion/react-inputs';

export function ExcelImportGrid() {
  const [data, setData] = useState<object[]>([]);

  const handleFileSelect = async (args: SelectEvent) => {
    const file = args.files[0]?.file;
    if (!file) return;

    try {
      const workbook = await read(await file.arrayBuffer());
      const sheetName = workbook.SheetNames[0];
      const worksheet = sheetName ? workbook.Sheets[sheetName] : undefined;
      if (!worksheet) throw new Error('The selected workbook has no worksheet.');
      setData(sheetToJson(worksheet, { defval: '' }));
    } catch (error) {
      console.error('Failed to parse the selected workbook:', error);
    }
  };

  return (
    <>
      <FileUpload
        autoUpload={false}
        accept=".xlsx,.xlsm"
        multiple={false}
        onSelect={handleFileSelect}
      >
        <BrowseButton>Choose Excel file</BrowseButton>
      </FileUpload>
      <Grid
        key={JSON.stringify(data.length ? Object.keys(data[0]) : [])}
        dataSource={data}
        enableDevMode={false}
      />
    </>
  );
}

```

Install `xlsx-format` in the consuming project. Handle parse failures in the application's normal error flow; do not silently replace invalid uploads with successful-looking empty data.

## Bind records and generate columns

Store parsed worksheet records in React state and pass them to `Grid.dataSource`. The documented example omits explicit `<Columns>` so the grid generates columns from the imported fields. It derives a grid key from the imported field names to refresh the generated columns when the workbook schema changes.

Imported records can then use grid operations such as sorting and filtering. The import workflow does not document spreadsheet formatting or formula preservation.

## Constraints & guardrails

- This example reads the first worksheet only. Select a different worksheet explicitly if the application needs another one.
- Surface file-read and parse failures; do not convert an invalid or sheetless workbook into a successful-looking empty result.
- Omit `<Columns>` to let the grid generate columns from record fields, and refresh the grid when the imported field names change.
- Do not promise preservation of workbook formatting or formulas; the documented workflow binds worksheet records.

## Related references

- For local and remote data binding, see [data-binding.md](./data-binding.md).
- For column configuration and generated columns, see [columns.md](./columns.md).
