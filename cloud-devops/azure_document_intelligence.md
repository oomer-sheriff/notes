# Azure Document Intelligence Guide

Formerly "Form Recognizer", this is an AI service to extract text, key-value pairs, tables, and structures from documents.

## Core Concepts

### 1. Prebuilt vs Custom Models
*   **Prebuilt**: Read-made models for Invoices, Receipts, W-2 forms, ID cards.
*   **Custom Neural**: Train on your own niche documents (e.g., a specific company's shipping manifest) by labeling just 5 examples.

### 2. Layout Analysis
It doesn't just read text; it understands geometry.
*   "This text is in the top-right header."
*   "This value '100' belongs to the column 'Total'."

## How to use it (Python)

Library: `azure-ai-formrecognizer`

```python
from azure.ai.formrecognizer import DocumentAnalysisClient
from azure.core.credentials import AzureKeyCredential

endpoint = "https://<your-resource>.cognitiveservices.azure.com/"
key = "<your-key>"

client = DocumentAnalysisClient(endpoint, AzureKeyCredential(key))

# Analyze a PDF from URL
poller = client.begin_analyze_document_from_url(
    "prebuilt-invoice",
    "https://example.com/invoice.pdf"
)
result = poller.result()

for idx, invoice in enumerate(result.documents):
    vendor_name = invoice.fields.get("VendorName")
    if vendor_name:
        print(f"Vendor: {vendor_name.value}")
    
    total = invoice.fields.get("InvoiceTotal")
    if total:
        print(f"Total: {total.value}")
```

## Why use it?
*   **Accuracy**: Far superior to Tesseract or standard open-source OCR for structured data.
*   **Speed**: Parses complex PDFs in seconds.
*   **Integration**: Outputs JSON that matches your database schema easily.
