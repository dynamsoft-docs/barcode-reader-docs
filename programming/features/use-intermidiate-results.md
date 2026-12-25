---
layout: default-layout
title: How to Use Intermediate Results
description: This page describes how to access and use intermediate results from the barcode recognition pipeline in Dynamsoft Barcode Reader SDK, such as grayscale images, binary images, and localization data.
keywords: intermediate results, IntermediateResult, IntermediateResultUnitType, how-to guides
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
--- 

# How to Use Intermediate Results

Apart from getting the results like barcode type, value, location, Dynamsoft Barcode Reader (DBR) also provides APIs for you to obtain the intermediate results like original image, transformed grayscale image, binarized image, text zone, and more for further analysis. See enum `IntermediateResultUnitType` ([C++]({{ site.dcvb_cpp_api }}core/enum-intermediate-result-unit-type.html) / [Python]({{ site.dcvb_python_api }}core/enum-intermediate-result-unit-type.html) / [.NET]({{ site.dcvb_dotnet_api }}core/enum-intermediate-result-unit-type.html) / [Java]({{ site.dcvb_java_api }}core/enum-intermediate-result-unit-type.html)) for the full list of supported intermediate result types. All these results can be obtained from a specific callback function within the class `IntermediateResultReceiver` ([C++]({{ site.dcvb_cpp_api }}capture-vision-router/auxiliary-classes/intermediate-result-receiver.html) / [Python]({{ site.dcvb_python_api }}capture-vision-router/auxiliary-classes/intermediate-result-receiver.html) / [.NET]({{ site.dcvb_dotnet_api }}capture-vision-router/auxiliary-classes/intermediate-result-receiver.html) / [Java]({{ site.dcvb_java_api }}capture-vision-router/auxiliary-classes/intermediate-result-receiver.html)).

**Note**: To obtain intermediate results, your license must include the Intermediate Results module in addition to the Barcode Reader module. The error code `EC_IRT_LICENSE_INVALID` ([C++]({{ site.dcvb_cpp_api }}core/enum-error-code.html) / [Python]({{ site.dcvb_python_api }}core/enum-error-code.html) / [.NET]({{ site.dcvb_dotnet_api }}core/enum-error-code.html) / [Java]({{ site.dcvb_java_api }}core/enum-error-code.html)) means that this module is invalid or not present.

Here we will show how to save the binarized image to your file system and output the localized barcode zone:

<div class="sample-code-prefix template2"></div>
   >- C++
   >
>
```cpp
#include <iostream>
#include "DynamsoftCaptureVisionRouter.h"
#include "DynamsoftLicense.h"
#include "DynamsoftUtility.h"
using namespace std;
using namespace dynamsoft::basic_structures;
using namespace dynamsoft::cvr;
using namespace dynamsoft::dbr::intermediate_results;
using namespace dynamsoft::intermediate_results;
using namespace dynamsoft::license;
using namespace dynamsoft::utility;

class MyIntermediateResultReceiver : public CIntermediateResultReceiver
{
public:
    virtual void OnBinaryImageUnitReceived(CBinaryImageUnit* pResult, const IntermediateResultExtraInfo* info)
    {
        const CImageData* img = pResult->GetImageData();
        CImageIO imageIO;
        imageIO.SaveToFile(img, "FULL-FILE-PATH", true);
    }
    virtual void OnLocalizedBarcodesReceived(CLocalizedBarcodesUnit* pResult, const IntermediateResultExtraInfo* info)
    {
        int count = pResult->GetCount();
        cout << "Localized " << count << " items" << endl;
        for (int i = 0; i < count; i++) {
            const CLocalizedBarcodeElement* locBarcode = pResult->GetLocalizedBarcode(i);
            CQuadrilateral location = locBarcode->GetLocation();
            cout << "Result " << i + 1 << endl;
            cout << "    Point 0: [" << location.points[0][0] << ", " << location.points[0][1] << "]" << endl;
            cout << "    Point 1: [" << location.points[1][0] << ", " << location.points[1][1] << "]" << endl;
            cout << "    Point 2: [" << location.points[2][0] << ", " << location.points[2][1] << "]" << endl;
            cout << "    Point 3: [" << location.points[3][0] << ", " << location.points[3][1] << "]" << endl;
        }
    }
};
class MyImageSourceStateListener : public CImageSourceStateListener
{
private:
    CCaptureVisionRouter* m_router;
public:
    MyImageSourceStateListener(CCaptureVisionRouter* cvRouter) : m_router(cvRouter) {}
    virtual void OnImageSourceStateReceived(ImageSourceState state)
    {
        // Stop when all images in the directory are processed.
        if (state == ISS_EXHAUSTED)
            m_router->StopCapturing();
    }
};
int main()
{
    char errorMsg[512] = {0};
    int errorCode = CLicenseManager::InitLicense("YOUR-LICENSE-KEY", errorMsg, 512);
    if (errorCode != EC_OK && errorCode != EC_LICENSE_WARNING) {
        cout << "License initialization failed: " << errorCode << ", " << errorMsg << endl;
        return 1;
    }
    CCaptureVisionRouter* cvRouter = new CCaptureVisionRouter;
    CDirectoryFetcher* dirFetcher = new CDirectoryFetcher;
    dirFetcher->SetDirectory("THE-DIRECTORY-THAT-HOLDS-THE-IMAGES");
    cvRouter->SetInput(dirFetcher);
    CIntermediateResultManager* irm = cvRouter->GetIntermediateResultManager();
    CIntermediateResultReceiver* irr = new MyIntermediateResultReceiver();
    irm->AddResultReceiver(irr);
    CImageSourceStateListener* listener = new MyImageSourceStateListener(cvRouter);
    cvRouter->AddImageSourceStateListener(listener);
    errorCode = cvRouter->StartCapturing(CPresetTemplate::PT_READ_BARCODES, true, errorMsg, 512);
    if (errorCode != EC_OK) {
        cout << "Error: " << errorCode << ", " << errorMsg << endl;
    }
    delete cvRouter;
    delete dirFetcher;
    delete listener;
    delete irr;
    return 0;
}
```

