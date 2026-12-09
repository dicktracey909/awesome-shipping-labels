# Awesome Shipping Labels [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of free tools, libraries and references for shipping labels, label printer languages (ZPL, EPL, TSPL), barcodes and shipping documents.

For developers who print labels from code, and for warehouse and ecommerce teams who need a barcode, a ZPL preview or a bill of lading without buying software. Libraries say their language and license; paid tools are marked.

## Contents

- [ZPL & Label Printer Languages](#zpl--label-printer-languages)
- [Label Design Tools](#label-design-tools)
- [Barcode Generators](#barcode-generators)
- [Barcode Scanning & Reading](#barcode-scanning--reading)
- [GS1, UPC & EAN](#gs1-upc--ean)
- [Shipping Documents](#shipping-documents)
- [Barcode Libraries](#barcode-libraries)
- [Label & Printer Libraries](#label--printer-libraries)
- [Printer Docs & References](#printer-docs--references)
- [Communities](#communities)

---

## ZPL & Label Printer Languages

View, convert and send ZPL, EPL, TSPL and other label printer languages.

- [ZPL Viewer](https://zplviewer.app/) - Paste ZPL code or open a .zpl file to see Zebra labels at 152 to 600 dpi and save them as PNG or PDF. Renders in the browser; the ZPL is not sent to a server.
- [Labelary ZPL API](https://labelary.com/service.html) - HTTP API that renders ZPL to PNG or PDF. Free with no sign-up or key, up to 3 requests a second and 5,000 a day.
- [Labelize](https://github.com/GOODBOY008/labelize) - Renders ZPL, EPL, TSPL, CPCL and DPL labels to PNG or PDF and converts images to ZPL or TSPL, as a CLI, HTTP server or WebAssembly module. Open source (MIT), Rust.
- [Virtual ZPL Printer](https://github.com/porrey/Virtual-ZPL-Printer) - Windows app that acts as a network Zebra printer and shows the labels your software sends to it, for testing without a printer. Open source (LGPL-3.0), C#.
- [Zebra Browser Print](https://www.zebra.com/us/en/support-downloads/software/printer-software/browser-print.html) - Free Zebra app and JavaScript library that let a web page send ZPL to a local or network Zebra printer.
- [QZ Tray](https://qz.io) - Desktop app and JavaScript API that send raw ZPL, EPL and other printer commands from a browser to a connected printer. Open source (LGPL-2.1), Java.
- [Zebra Printer Setup Utilities](https://www.zebra.com/us/en/software/printer-software/zebra-setup-utility.html) - Free Windows tool from Zebra for configuring Zebra printers and sending commands, files, fonts and graphics to them.
- [Shakbar ZPL Viewer](https://shakbarlabs.com/zpl-viewer/) - Paste or open ZPL to preview the labels at 4x6 in or 100x150 mm and 203 or 300 dpi, then save them as PNG or as one PDF with a page per label. Runs in the browser; the ZPL is not uploaded.

## Label Design Tools

Design labels visually and print them.

- [ZebraDesigner 3 Essentials](https://www.zebra.com/us/en/support-downloads/software/printer-software/zebra-designer-3-downloads.html) - Zebra's free Windows label designer for barcode labels on Zebra printers. The installer also holds the paid Professional edition; choose Essentials to use it free.
- [ZPLab](https://zplab.org/) - Visual ZPL label designer that runs in the browser or as a desktop app, with text, barcodes, shapes and the generated ZPL shown side by side. Open source (MIT), TypeScript.
- [gLabels](https://glabels.org) - Desktop program for designing and printing labels and business cards on sheet label stock, with barcode support. Open source (GPL-3.0), C++/Qt.
- [Avery Design & Print](https://www.avery.com/software/design-and-print/) - Free online editor for Avery sheet labels, including shipping and address labels, with templates and mail merge.

## Barcode Generators

Make barcodes to print on products, labels and documents.

- [UPC Generator](https://upcgenerator.app/) - Draws the UPC-A barcode for a number you already have, adding or checking the check digit, as SVG, PDF or PNG. Runs in the browser.
- [Data Matrix Generator](https://datamatrixgenerator.app/) - Makes Data Matrix ECC 200 codes at an exact print size in millimetres, one or many at once, as SVG, PDF or PNG. Runs in the browser.
- [Zint Barcode Studio](https://zint.org.uk) - Desktop and command-line barcode generator for more than 50 linear, stacked, postal and 2D symbologies. Open source (BSD library, GPL front ends), C.

## Barcode Scanning & Reading

Read barcodes from a camera or an image.

- [Barcode Reader](https://barcodereader.app/) - Reads barcodes and QR codes from the camera, an image file or a pasted screenshot, with no app to install. Pictures are not uploaded.
- [Binary Eye](https://github.com/markusfisch/BinaryEye) - Android barcode scanner app that reads 1D and 2D codes with no ads, also on F-Droid and Google Play. Open source (MIT), Kotlin.
- [Barcode Detection API (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Barcode_Detection_API) - Reference for the browser API that detects barcodes in images and camera frames, with the list of supported formats.

## GS1, UPC & EAN

Official GS1 tools and standards for product and shipment identifiers: GTIN, UPC, EAN, SSCC.

- [GS1 Check Digit Calculator](https://www.gs1.org/services/check-digit-calculator) - Official GS1 tool that calculates the check digit for a GTIN, SSCC, GLN and other GS1 keys.
- [Verified by GS1](https://www.gs1.org/services/verified-by-gs1) - GS1's lookup for checking a GTIN, GLN or SSCC and finding the company that licensed it, with the product data registered for it.
- [GS1 US: How to Get UPC Barcodes](https://www.gs1us.org/upcs-barcodes-prefixes/how-to-get-a-upc-barcode) - GS1 US guide to licensing a GS1 Company Prefix or single GTINs to get UPC numbers for US retail.
- [GS1 General Specifications](https://www.gs1.org/standards/barcodes-epcrfid-id-keys/gs1-general-specifications) - The core GS1 standard for identification keys, barcode symbols, application identifiers and label rules.
- [GS1 Application Identifiers](https://ref.gs1.org/ai/) - Searchable reference of every GS1 Application Identifier, such as (00) SSCC, (01) GTIN and (10) batch, with formats.
- [GS1 Logistic Label Guideline](https://www.gs1.org/standards/gs1-logistic-label-guideline) - GS1's guideline for the layout and content of SSCC pallet and carton labels using GS1-128 barcodes.
- [GS1 Digital Link](https://www.gs1.org/standards/gs1-digital-link) - GS1 standard for writing GS1 keys as web URIs, used in QR codes on products.
- [GS1 Barcode Syntax Resource](https://www.gs1.org/standards/gs1-barcodes/gs1-barcode-syntax-resource) - GS1's machine-readable rules and tools for checking and converting GS1 Application Identifier data in barcodes.

## Shipping Documents

Bills of lading, commercial invoices, packing slips, tariff codes and freight class.

- [Bill of Lading Form](https://billofladingform.app/) - Fill in a bill of lading in the standard US layout, with the totals added up, and download a PDF or a blank form. Runs in the browser.
- [FedEx Freight Bill of Lading and Forms](https://www.fedexfreight.com/en-us/rate-ship/shipping/forms) - Explains each field of an LTL bill of lading, with printable BOL forms and other freight shipping forms.
- [NMFTA](https://nmfta.org) - Publisher of the National Motor Freight Classification (NMFC) that sets LTL freight class, and of SCAC carrier codes. Class lookups in ClassIT+ are a paid subscription.
- [19 CFR 141.86: Contents of Invoices](https://www.ecfr.gov/current/title-19/chapter-I/part-141/subpart-F/section-141.86) - The US regulation that lists what a commercial invoice for imported goods must state.
- [DHL: How to Prepare a Commercial Invoice](https://www.dhl.com/discover/en-us/global-logistics-advice/essential-guides/how-to-prepare-a-commercial-invoice) - DHL guide to the parties, item details, HS codes, country of origin and values a commercial invoice needs for US customs.
- [Harmonized Tariff Schedule (USITC)](https://hts.usitc.gov) - Official search of US import tariff codes and duty rates, used for HTS codes on commercial invoices.
- [Schedule B Search Engine](https://uscensus.prod.3ceonline.com/) - US Census Bureau tool that finds the Schedule B export code for a product from a plain description.
- [UK Trade Tariff](https://www.trade-tariff.service.gov.uk/find_commodity) - UK government lookup for commodity codes, duty and VAT rates for imports and exports.
- [Incoterms Rules (ICC)](https://iccwbo.org/business-solutions/incoterms-rules/) - The International Chamber of Commerce's page on the eleven Incoterms trade terms used on commercial invoices and contracts.
- [USPS International Mail Manual 123: Customs Forms](https://pe.usps.com/text/imm/immc1_009.htm) - USPS rules for which customs form (PS Form 2976 or 2976-A) each international mail piece needs and how to complete it.
- [OneCart Packing Slip Generator](https://www.getonecart.com/tools/packing-slip-template/) - Free web form that builds a packing slip with order number, ship-to address and SKU lines, and downloads it as PDF. No sign-up.
- [Zoho Inventory Packing Slip Generator](https://www.zoho.com/inventory/packing-slip-generator/) - Free online form that produces a printable packing slip without an account.
- [Vertex42 Packing Slip Template](https://www.vertex42.com/ExcelTemplates/packing-slip.html) - Free packing slip spreadsheet for Excel, OpenOffice and Google Sheets that pairs with Vertex42's invoice and purchase order templates.

## Barcode Libraries

Open-source libraries for generating and reading barcodes in code.

- [ZXing](https://github.com/zxing/zxing) - The original multi-format 1D and 2D barcode reading and writing library for Java and Android, now in maintenance mode. Open source (Apache-2.0), Java.
- [zxing-cpp](https://github.com/zxing-cpp/zxing-cpp) - Actively developed C++ port of ZXing for reading and writing barcodes, with Python, .NET, Android, iOS and WebAssembly wrappers. Open source (Apache-2.0), C++.
- [ZXing.Net](https://github.com/micjahn/ZXing.Net) - .NET port of ZXing for reading and generating barcodes. Open source (Apache-2.0), C#.
- [zxing-js/library](https://github.com/zxing-js/library) - JavaScript and TypeScript port of ZXing for reading 1D and 2D barcodes in the browser and Node.js. Open source (Apache-2.0), TypeScript.
- [zxing-wasm](https://github.com/Sec-ant/zxing-wasm) - zxing-cpp compiled to WebAssembly for reading and writing barcodes in browsers, Node.js, Bun and Deno. Open source (MIT), TypeScript.
- [barcode-detector](https://github.com/Sec-ant/barcode-detector) - Polyfill for the browser Barcode Detection API, built on zxing-cpp WebAssembly, for browsers without native support. Open source (MIT), TypeScript.
- [Quagga2](https://github.com/ericblade/quagga2) - Browser library that reads 1D barcodes such as EAN, UPC and Code 128 from a live camera stream or images. Open source (MIT), TypeScript.
- [ZBar](https://github.com/mchehab/zbar) - Library and command-line tools for reading barcodes from images, video and webcams, with Python bindings via pyzbar. Open source (LGPL-2.1), C.
- [bwip-js](https://github.com/metafloor/bwip-js) - Generates over 100 barcode types, including GS1-128, Data Matrix, PDF417 and postal codes, in the browser or Node.js. Open source (MIT), JavaScript.
- [JsBarcode](https://github.com/lindell/JsBarcode) - Generates 1D barcodes such as Code 128, EAN, UPC and ITF as SVG, canvas or images in the browser and Node.js. Open source (MIT), JavaScript.
- [python-barcode](https://github.com/WhyNotHugo/python-barcode) - Generates EAN, UPC, Code 128, Code 39, ISBN and other 1D barcodes as SVG or images, with no required dependencies. Open source (MIT), Python.
- [Okapi Barcode](https://github.com/woo-j/OkapiBarcode) - Barcode encoding library covering a wide range of 1D, 2D, postal and GS1 symbologies. Open source (Apache-2.0), Java.
- [boombuler/barcode](https://github.com/boombuler/barcode) - Go package for creating Code 128, EAN, Data Matrix, QR, PDF417 and other barcodes as images. Open source (MIT), Go.
- [php-barcode-generator](https://github.com/picqer/php-barcode-generator) - Generates 1D barcodes as SVG, PNG, JPG or HTML from PHP with no framework required. Open source (LGPL-3.0), PHP.
- [Barby](https://github.com/toretore/barby) - Ruby library for creating barcodes, with outputters that turn them into images, PDF and other formats. Open source (MIT), Ruby.
- [Biip](https://github.com/jodal/biip) - Parses the data in scanned barcodes, including GTINs, SSCCs and GS1 Application Identifier strings, into fields. Open source (Apache-2.0), Python.
- [GS1 Barcode Syntax Engine](https://github.com/gs1/gs1-syntax-engine) - GS1's own library for validating GS1 Application Identifier data and converting between barcode message, bracketed and Digital Link formats. Open source (Apache-2.0), C with C#, Java/Kotlin, Swift and JavaScript (WebAssembly) bindings.
- [GS1 Digital Link Toolkit](https://github.com/gs1/GS1DigitalLinkToolkit.js) - GS1's JavaScript toolkit for converting between GS1 element strings and GS1 Digital Link URIs. Open source (Apache-2.0), JavaScript.

## Label & Printer Libraries

Open-source libraries for building ZPL labels and talking to label printers.

- [BinaryKits.Zpl](https://github.com/BinaryKits/BinaryKits.Zpl) - .NET libraries for building ZPL labels in code, plus a local ZPL-to-image viewer and a Labelary client. Open source (MIT), C#.
- [zpl-image](https://github.com/metafloor/zpl-image) - Converts PNG, JPEG and GIF images to ZPL GRF bitmaps in the browser or Node.js, for printing logos and graphics. Open source (MIT), JavaScript.
- [Zebrafy](https://github.com/miikanissi/zebrafy) - Converts PDF files and images to ZPL graphics and ZPL back to PDF or images. Open source (LGPL-3.0), Python.
- [zebrash](https://github.com/ingridhq/zebrash) - Renders ZPL label files to raster images without a printer or external service. Open source (MIT), Go.
- [JSZPL](https://github.com/DanieLeeuwner/JSZPL) - Builds ZPL II labels from JavaScript objects for text, barcodes, boxes and graphics. Open source (GPL-3.0), JavaScript.
- [zpl (Python)](https://github.com/cod3monk/zpl) - Python library for building ZPL2 labels in code and previewing them. Open source (AGPL-3.0), Python.
- [Zebra Link-OS Multiplatform SDK](https://www.zebra.com/us/en/support-downloads/software/printer-software/link-os-multiplatform-sdk.html) - Free Zebra SDK for building apps that find, configure and print to Zebra printers on several platforms. Not open source.

## Printer Docs & References

Official programming manuals for label printer languages.

- [Zebra ZPL II Programming Guide (PDF)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf) - Zebra's full reference for ZPL II, ZBI 2 and Set-Get-Do commands, 1,769 pages.
- [Zebra ZPL Commands (online)](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-zpl-zpl-commands.html) - The same ZPL command reference as searchable web pages on Zebra's documentation site.
- [Zebra EPL Programming Guide (PDF)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/epl2-pm-en.pdf) - Zebra's reference for the Eltron Programming Language (EPL2) used by older Zebra and Eltron desktop printers.
- [Zebra CPCL Programming Manual (PDF)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/cpcl-pm-en.pdf) - Zebra's reference for CPCL, the command language of its mobile receipt and label printers.
- [TSC TSPL/TSPL2 Programming Manual (PDF)](https://fs.tscprinters.com/system/files/31-0000001-00_tspl_tspl2_programming_3_0.pdf) - TSC's command reference for TSPL and TSPL2, used by TSC printers and many low-cost thermal label printers.
- [Labelary ZPL Documentation](https://labelary.com/docs.html) - Short, readable explanations of common ZPL commands with example labels.

## Communities

Where to ask questions about label printing, barcodes and shipping.

- [Stack Overflow: zpl](https://stackoverflow.com/questions/tagged/zpl) - Questions and answers on writing and debugging ZPL, about 680 questions.
- [Stack Overflow: zebra-printers](https://stackoverflow.com/questions/tagged/zebra-printers) - Questions on connecting to and printing from Zebra printers in many languages, about 1,000 questions.
- [Stack Overflow: barcode](https://stackoverflow.com/questions/tagged/barcode) - Questions on generating, printing and scanning barcodes, about 3,100 questions.
- [Zebra Developer Portal](https://developer.zebra.com) - Zebra's developer site with forums, blog posts and documentation for its printer SDKs, Browser Print and Cloud Print API.
- [r/logistics](https://www.reddit.com/r/logistics/) - Reddit community for freight, warehousing and shipping work, including BOL and freight class questions.
- [r/FulfillmentByAmazon](https://www.reddit.com/r/FulfillmentByAmazon/) - Reddit community for Amazon FBA sellers, with frequent threads on FNSKU labels, UPCs and GS1 barcodes.

## Contributing

Suggestions are welcome, including your own tool or library. Read the [contribution guidelines](contributing.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
