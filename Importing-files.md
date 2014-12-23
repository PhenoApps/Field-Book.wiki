# Field file
Field files can be in CSV or XLS format. Three columns are required for a field file: a unique identifier, a primary order, and a secondary order.
## Unique identifier
The **Unique ID** is used to associate data with a specific plot. Unique IDs must be unique within and across fields. If you are using barcoded plants or plots, the barcode should match the Unique ID. In the example file included with Field Book, the Unique ID is the _plot_id_.
## Primary order
The **Primary Order** is a column used to help navigate through the field. Common columns that might be used for the Primary Order are row, range, or column. In the sample file, the Primary Order is _range_.
## Secondary order
The **Secondary Order** is another column used to help navigate through the field and appears directly below the Primary Order on the main screen. Common columns that might be used for the Secondary Order are row, range, or column. In the sample file, the Secondary Order is _plot_.
# Trait file
Trait files are created in the app and are exported as TRT files. These files can be transferred between devices to ensure traits within and between programs match in both names and restrictions.