# 🔍 DFIR Metadata Analysis using ExifTool

## 📌 Overview

This project demonstrates how to extract and analyze metadata from digital files using ExifTool. Metadata contains hidden information such as date, time, device details, and location, which is useful in digital forensic investigations.

## 🎯 Objectives

* Extract metadata from images and files
* Analyze important details such as date, time, and device information
* Identify GPS location data
* Understand the origin and history of files
* Demonstrate how metadata supports digital investigations

## 🛠️ Tool Used

* ExifTool

## ⚙️ Installation
sudo apt install libimage-exiftool-perl

## 📂 Project Workflow

1. Install ExifTool
2. Create an evidence folder
3. Collect sample images
4. Extract metadata using ExifTool
5. Analyze important metadata fields
6. Extract GPS coordinates
7. Verify the location using Google Maps

## 📍 Key Commands

# Extract full metadata
exiftool (File Name)

# Extract original date and time
exiftool -DateTimeOriginal (File Name)

# Extract device information
exiftool -Make -Model (File Name)

# Extract GPS coordinates (decimal format)
exiftool -n -GPSLatitude -GPSLongitude (File Name)

## 🧪 Use Cases

* Digital forensic investigations
* Evidence verification
* Timeline reconstruction
* Device identification
* Location tracking

## 📊 Conclusion

This project demonstrates how metadata analysis helps extract important information from digital files and supports digital forensic investigations.

## 🔐 Note

* This project is created for educational purposes
* Sample data is used for demonstration
* No sensitive or personal data is included

## 👨‍💻 Author

**P.R. Rajani**
