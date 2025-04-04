# Welcome to the From_MP4_to_DOCX wiki!

# Why this script was created:
	
## Problem:

You are reading some documents on your laptop that you will no longer have access to after a specific time. Therefore, you won't be able to read them later, and you cannot copy or email this content to yourself. However, you should keep these documents because you might want to read them later, to print or create personalised material.

### Requirements:

	Install ffmpeg.exe (this is an open source and can be installed in Windows 11 and be accessed throughout the command line MS-DOS; see how at the end of this document)

	Install: tesseract (this is an open source and can be installed in Windows 11 and be accessed throughout the command line MS-DOS; see how at end of this document)
![FFmpeg](https://img.shields.io/badge/Tool-FFmpeg-green)
![Tesseract](https://img.shields.io/badge/Tool-Tesseract-blue)
![OCR](https://img.shields.io/badge/Category-OCR-yellow)


	After that, use this script:

### Use this script to:
You can break the MP4 file into segments as needed. For example, if you have an MP4 file you filmed of a document (e.g., PDF, Word, etc.) and want to convert it back to a Word format file.

Suppose you have a file named GH020138.MP4 that contains a PDF you recorded on your laptop using your GoPro camera or mobile phone.
	
The segment from the beginning of this file, position 00:00:00 to position 00:02:04, contains the entire PDF.

Steps:
* Create a small MP4 file that only has the piece of the file that interests you.
* For each second of this file, create a PNG file
* Convert these PNG files to .TXT files using the OCR 
	   program: tesseract

		for %i in (output_frame_*.png) do tesseract %i %~ni

* Combine all TXT files and use MS-WORLD to edit and correct them.

* Please, following the instructions in the README file.


