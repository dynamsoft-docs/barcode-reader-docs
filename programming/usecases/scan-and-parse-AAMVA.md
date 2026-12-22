---
layout: default-layout
title: Scan and parse PDF417 on AAMVA documents
description: Dynamsoft Barcode Reader SDK Use Case - Scan and parse PDF417 on AAMVA documents
keywords: input, barcode, use-case, AAMVA, parse
noTitleIndex: true
---

# Scan and parse PDF417 on AAMVA documents

The PDF417 barcode on an AAMVA compatible driver's license contains a lot of information which is encoded following the DL/ID Card Design Standard. In this article, we explore how to read and extract the information.

## Read the barcode

The first step is to get the encoded information from the barcode. The following code reads the PDF417 barcode from an image with `CaptureVisionRouter` of the `dynamsoft-barcode-reader-bundle` package.

<div class="sample-code-prefix template2"></div>
   >- Javascript
   >
>
```html
<script src="https://cdn.jsdelivr.net/npm/dynamsoft-barcode-reader-bundle@11.6.6000/dist/dbr.bundle.js"></script>
<script>
Dynamsoft.License.LicenseManager.initLicense("DLS2eyJvcmdhbml6YXRpb25JRCI6IjIwMDAwMSJ9");
let barcodeResultItem = null;
(async () => {
    try {
        const router = await Dynamsoft.CVR.CaptureVisionRouter.createInstance();
        // Uses the preset template for dense barcodes, and reads only PDF417 barcodes.
        const settings = await router.getSimplifiedSettings("ReadDenseBarcodes");
        settings.barcodeSettings.barcodeFormatIds = Dynamsoft.DBR.EnumBarcodeFormat.BF_PDF417;
        await router.updateSettings("ReadDenseBarcodes", settings);
        // Reads the barcode from an image. Replace the URL with your own image.
        const result = await router.capture("driver-license.jpg", "ReadDenseBarcodes");
        barcodeResultItem = result.decodedBarcodesResult?.barcodeResultItems?.[0];
    } catch (ex) {
        alert(ex.message);
        throw ex;
    }
})();
</script>
```

To read the barcode from the camera, see the sample code linked at the end of this page.

Now that we have the barcode result (`barcodeResultItem`), the next step is to parse its data to extract useful information.

## Parse the data string

The encoded data is not readable, therefore, we parse it to extract the actual information we need. The following code loads the AAMVA specification and parses the `bytes` of the barcode result with `CodeParser`. Run it in an async function, after the first part has set `barcodeResultItem`.

<div class="sample-code-prefix template2"></div>
   >- Javascript
   >
>
```js
// Loads the specification for AAMVA driver licenses and ID cards.
await Dynamsoft.DCP.CodeParserModule.loadSpec("AAMVA_DL_ID");
const parser = await Dynamsoft.DCP.CodeParser.createInstance();
const parsedResultItem = await parser.parse(barcodeResultItem.bytes);
// Checks the readable information in the console
console.log(parsedResultItem.codeType);
console.log(JSON.parse(parsedResultItem.jsonString));
```

> If you are using the JavaScript edition, also check out:
>
<!-- * <a target = "_blank" href="https://demo.dynamsoft.com/Samples/DBR/JS/4.use-case/2.read-a-drivers-license.html?utm_source=usecaseArticle">Read the PDF417 Barcode on the Driver's License - Demo</a>-->
> * <a target = "_blank" href="https://github.com/Dynamsoft/barcode-reader-javascript-samples/tree/main/scenarios/read-a-drivers-license?utm_source=usecaseArticle">Read the PDF417 Barcode on the Driver's License - Source Code</a>
