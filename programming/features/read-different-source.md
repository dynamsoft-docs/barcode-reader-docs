---
layout: default-layout
title: Read Image from Different Sources - Dynamsoft Barcode Reader SDK
description: This page describes how to read barcodes from different image sources in Dynamsoft Barcode Reader SDK, covering the capture methods of CaptureVisionRouter for file paths, in-memory images, and raw pixel buffers.
keywords: Different Source
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
---

# Read Barcode from Different Image Sources

The DBR algorithm provides multiple ways to read barcodes from different image sources. This article will introduce the following sources.

- File path: Decode barcodes from a still image. You have to specify the file path.
- File in memory: Decode barcodes from an image file in memory.
- Image buffer: Decode barcodes with buffered image data and the width, height, stride and pixel format of the image.

You use the `capture` method of `CaptureVisionRouter` for all of them. The method also takes the name of the barcode decoding template. The samples below use the preset template for reading barcodes.

## Read from a File Path

<div class="sample-code-prefix template2"></div>
   >- Android
   >- Objective-C
   >- Swift
   >- C++
   >- C#
   >- Java
   >- Python
   >
>```java
// `cvr` is an instance of `CaptureVisionRouter`.
CapturedResult result = cvr.capture("your file path", EnumPresetTemplate.PT_READ_BARCODES);
```
>```objc
// `cvr` is an instance of `DSCaptureVisionRouter`.
DSCapturedResult *result = [cvr captureFromFile:@"your file path" templateName:DSPresetTemplateReadBarcodes];
```
>```swift
// `cvr` is an instance of `CaptureVisionRouter`.
let result = cvr.captureFromFile("your file path", templateName: PresetTemplate.readBarcodes.rawValue)
```
>```cpp
// `cvRouter` is a pointer to a `CCaptureVisionRouter` instance.
CCapturedResult* result = cvRouter->Capture("your file path", CPresetTemplate::PT_READ_BARCODES);
// Process the result, and then release it.
result->Release();
```
>```csharp
// `cvRouter` is an instance of `CaptureVisionRouter`.
CapturedResult? result = cvRouter.Capture("your file path", PresetTemplate.PT_READ_BARCODES);
```
>```java
// `cvRouter` is an instance of `CaptureVisionRouter`.
CapturedResult result = cvRouter.capture("your file path", EnumPresetTemplate.PT_READ_BARCODES);
```
>
```python
# `cvr_instance` is an instance of `CaptureVisionRouter`.
result = cvr_instance.capture("your file path", EnumPresetTemplate.PT_READ_BARCODES.value)
```

## Read from a File in Memory

The `capture` method can also decode the bytes of an image file, such as a PNG or JPEG file that you have read into memory.

<div class="sample-code-prefix template2"></div>
   >- Android
   >- Objective-C
   >- Swift
   >- C++
   >- C#
   >- Java
   >- Python
   >
>```java
//TODO: read the image file and get the byte data `fileBytes`
CapturedResult result = cvr.capture(fileBytes, EnumPresetTemplate.PT_READ_BARCODES);
```
>```objc
NSData *fileBytes = [NSData dataWithContentsOfFile:@"your file path"];
DSCapturedResult *result = [cvr captureFromFileBytes:fileBytes templateName:DSPresetTemplateReadBarcodes];
```
>```swift
if let fileBytes = try? Data(contentsOf: URL(fileURLWithPath: "your file path")) {
   let result = cvr.captureFromFileBytes(fileBytes, templateName: PresetTemplate.readBarcodes.rawValue)
}
```
>```cpp
// Requires <fstream>, <iterator> and <vector>.
std::ifstream file("your file path", std::ios::binary);
std::vector<unsigned char> fileBytes((std::istreambuf_iterator<char>(file)), std::istreambuf_iterator<char>());
CCapturedResult* result = cvRouter->Capture(fileBytes.data(), static_cast<int>(fileBytes.size()), CPresetTemplate::PT_READ_BARCODES);
// Process the result, and then release it.
result->Release();
```
>```csharp
byte[] fileBytes = File.ReadAllBytes("your file path");
CapturedResult? result = cvRouter.Capture(fileBytes, PresetTemplate.PT_READ_BARCODES);
```
>```java
// `Files.readAllBytes` throws `IOException`.
byte[] fileBytes = Files.readAllBytes(Paths.get("your file path"));
CapturedResult result = cvRouter.capture(fileBytes, EnumPresetTemplate.PT_READ_BARCODES);
```
>
```python
# Read the image file and transfer it into bytes.
with open("your file path", "rb") as f:
   file_bytes = f.read()
result = cvr_instance.capture(file_bytes, EnumPresetTemplate.PT_READ_BARCODES.value)
```

## Read from an Image Buffer

The `capture` method can also decode a memory buffer that contains image pixels in a defined format. This is generally used for video frames. The image data has the following properties:

- Bytes: The array of bytes that contains the image data.
- Width: The width of the image (in pixels).
- Height: The height of the image (in pixels).
- Stride: The stride (or scan width) of the image.
- Format: The image pixel format used in the image byte array. View all available formats in `EnumImagePixelFormat`.

<div class="sample-code-prefix template2"></div>
   >- Android
   >- Objective-C
   >- Swift
   >- C++
   >- C#
   >- Java
   >- Python
   >
>```java
//TODO: parse the image and convert it into raw buffer data `bufferBytes`. The arrangement of the pixels in the `bufferBytes` is determined by the `format` parameter.
ImageData imageData = new ImageData();
imageData.bytes = bufferBytes;
imageData.width = width;
imageData.height = height;
imageData.stride = stride;
imageData.format = format;
CapturedResult result = cvr.capture(imageData, EnumPresetTemplate.PT_READ_BARCODES);
```
>```objc
//TODO: parse the image and convert it into raw buffer data `bufferBytes`. The arrangement of the pixels in the `bufferBytes` is determined by the `format` parameter.
DSImageData *imageData = [[DSImageData alloc] initWithBytes:bufferBytes width:width height:height stride:stride format:format orientation:0 tag:nil];
DSCapturedResult *result = [cvr captureFromBuffer:imageData templateName:DSPresetTemplateReadBarcodes];
```
>```swift
//TODO: parse the image and convert it into raw buffer data `bufferBytes`. The arrangement of the pixels in the `bufferBytes` is determined by the `format` parameter.
let imageData = ImageData(bytes: bufferBytes, width: width, height: height, stride: stride, format: format, orientation: 0, tag: nil)
let result = cvr.captureFromBuffer(imageData, templateName: PresetTemplate.readBarcodes.rawValue)
```
>```cpp
// `bufferBytes`, `width`, `height`, `stride` and `format` describe your image.
CImageData imageData(static_cast<unsigned long long>(stride) * height, bufferBytes, width, height, stride, format);
CCapturedResult* result = cvRouter->Capture(&imageData, CPresetTemplate::PT_READ_BARCODES);
// Process the result, and then release it.
result->Release();
```
>```csharp
// `bufferBytes`, `width`, `height`, `stride` and `format` describe your image.
ImageData imageData = new ImageData(bufferBytes, width, height, stride, format);
CapturedResult? result = cvRouter.Capture(imageData, PresetTemplate.PT_READ_BARCODES);
```
>```java
// `bufferBytes`, `width`, `height`, `stride` and `format` describe your image.
ImageData imageData = new ImageData(bufferBytes, width, height, stride, format, 0, null);
CapturedResult result = cvRouter.capture(imageData, EnumPresetTemplate.PT_READ_BARCODES);
```
>
```python
# Decoding with an OpenCV image.
cv_image = cv2.imread("your file path")
result = cvr_instance.capture(cv_image, EnumPresetTemplate.PT_READ_BARCODES.value)
```
