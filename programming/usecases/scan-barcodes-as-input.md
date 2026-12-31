---
layout: default-layout
title: Scan Barcodes as Input
description: Dynamsoft Barcode Reader SDK Use Case - Scan Barcodes as Input
keywords: input, barcode, use-case
noTitleIndex: true
---

# Scan Barcodes as Input

In some cases, the information contained in a barcode symbol is exactly what is needed to fill a form. For example, you can scan the Universal Product Code (UPC or UPC Code) on a product to search for it in an online store, or you can scan the barcode on a courier package to see where it has been.

The following code opens the `BarcodeScanner` when the user clicks an input box, and fills the box with the result.

```html
<input id="input-to-fill" type="text" readonly="true" placeholder="Barcode Result">
<script src="https://cdn.jsdelivr.net/npm/dynamsoft-barcode-reader-bundle@11.6.6000/dist/dbr.bundle.js"></script>
<script>
document.getElementById("input-to-fill").addEventListener("click", async function () {
    // A `BarcodeScanner` instance is disposed after `launch()` completes, so create one for each scan.
    const barcodeScanner = new Dynamsoft.BarcodeScanner({
        license: "DLS2eyJvcmdhbml6YXRpb25JRCI6IjIwMDAwMSJ9"
    });
    try {
        const result = await barcodeScanner.launch();
        if (result.barcodeResults.length) {
            this.value = result.barcodeResults[0].text;
        }
    } catch (ex) {
        alert(ex.message);
        throw ex;
    }
});
</script>
```
