---
layout: default-layout
title: Read Barcode from Video Streaming - Dynamsoft Barcode Reader SDK
description: This page describes how to read barcodes from a video stream in Dynamsoft Barcode Reader JavaScript edition using the BarcodeScanner class, with a quick-start code example.
keywords: Different Source
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
---

# Read Barcode from Video Streaming

`BarcodeScanner` is the class to use for video streaming barcode decoding. An example on how to quickly use `BarcodeScanner` is shown below:

```html
<!DOCTYPE html>
<html>
<body>
    <script src="https://cdn.jsdelivr.net/npm/dynamsoft-barcode-reader-bundle@11.6.6000/dist/dbr.bundle.js"></script>
    <script>
        // Specifies a license, you can visit https://www.dynamsoft.com/customer/license/trialLicense?product=dbr&utm_source=guide&package=js to get your own trial license good for 30 days.
        const barcodeScanner = new Dynamsoft.BarcodeScanner({
            license: "DLS2eyJvcmdhbml6YXRpb25JRCI6IjIwMDAwMSJ9"
        });
        // Opens the camera and scans
        (async () => {
            const result = await barcodeScanner.launch();
            if (result.barcodeResults.length > 0) {
                alert(result.barcodeResults[0].text);
            }
        })();
    </script>
</body>
</html>
```
