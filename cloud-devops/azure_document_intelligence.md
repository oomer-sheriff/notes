# Azure Document Intelligence (Deep Dive)

Formerly known as Form Recognizer, this service applies advanced machine learning to extract text, key-value pairs, selection marks, and tables from documents.

## 1. Architecture & Models

### Prebuilt Models (Zero-Shot)
These are trained by Microsoft on millions of documents.
*   **Read (OCR)**: Extracts raw text. Good for handwritten notes.
*   **General Document**: Extracts Key-Value pairs ("Total: $500").
*   **Layout**: Extracts Tables, Checkboxes, and Paragraphs. Preserves structure.
*   **Specific**: Invoice, Receipt, ID Card, Health Insurance Card, W-2.

### Custom Models (Few-Shot)
Train on *your* data.
*   **Custom Template (Form)**: Uses visual templates. Fast to train (needs ~5 forms). Good for rigid forms (DMV forms).
*   **Custom Neural**: Deep Learning based. Slower to train. Understands *context*. Good for unstructured data (Contracts, Complex Reports).

## 2. The Extraction Pipeline

1.  **Analyze**: Submit PDF/Image to API. Returns a `Result ID`. (Async operation).
2.  **Poll**: Check status of `Result ID` until `succeeded`.
3.  **Result**: Receive a massive JSON object containing:
    *   `content`: Full text.
    *   `pages`: Dimensions, Unit.
    *   `tables`: Row/Column indices, Bounding boxes.
    *   `key_value_pairs`: "Invoice No" -> "12345".
    *   `styles`: Handwriting vs Print.

## 3. Confidence Scores
Every extracted field has a `confidence` (0.0 to 1.0).
*   **Thresholding Logic**:
    ```python
    if field.confidence > 0.8:
        auto_approve()
    else:
        send_to_human_review_queue()
    ```
*   **Human-in-the-loop**: Essential for production systems. Never trust OCR 100%.

## 4. Integration Best Practices (Python)

### Polling Implementation
Don't write a `while True` loop manually. Use the SDK's `begin_analyze_document` which handles polling.

```python
from azure.ai.formrecognizer import DocumentAnalysisClient
from azure.core.credentials import AzureKeyCredential

# Robust Client Setup
client = DocumentAnalysisClient(
    endpoint=endpoint, 
    credential=AzureKeyCredential(key),
    headers={"x-ms-useragent": "my-app/1.0"} # Good for tracing
)

def search_tables(result):
    for table in result.tables:
        print(f"Table {table.table_idx} has {table.row_count} rows")
        for cell in table.cells:
            # Bounding Regions are [x, y, x, y...]
            print(f"Cell ({cell.row_index},{cell.column_index}): '{cell.content}'")
```

### Security
*   **Managed Identities**: Instead of hardcoding keys, use Azure AD Managed Identity if running on Azure Functions/VMs.
*   **Private Endpoints**: Ensure document traffic never traverses the public internet.

## 5. Cost Optimization
*   **Price**: Per page.
*   **Strategy**: Don't send *every* page of a 100-page PDF if you only need the first page. Split PDFs before sending.
