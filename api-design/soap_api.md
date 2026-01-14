# SOAP Guide (Simple Object Access Protocol)

SOAP is a protocol (not just an architectural style) for exchanging structure information. It relies heavily on XML and is known for its strict standards.

## Core Concepts

### 1. XML Only
Unlike REST which can use JSON, XML, or plain text, SOAP exclusively uses **XML** for messages.

### 2. The Envelope
Every message has a rigid structure:
*   **Envelope**: The root element wrapping everything.
*   **Header**: Meta data (authentication tokens, routing).
*   **Body**: The actual payload (request or response).
*   **Fault**: Error details (if any).

### 3. WSDL (Web Services Description Language)
The "Contract". A machine-readable XML file that describes:
*   What functions are available.
*   The exact data types for parameters and return values.
*   Where the service is located.

## Why is it used? (Enterprise Features)
SOAP has built-in standards (WS-*) that REST lacks:

*   **WS-Security**: Enterprise-grade security extensions (Encryption, Digital Signatures).
*   **WS-AtomicTransaction**: ACID compliant transactions. (If one step fails, the whole chain rolls back). Crucial for banking.
*   **WS-ReliableMessaging**: Guarantees delivery even if the connection drops.

## Example
**Request:**
```xml
<soap:Envelope xmlns:soap="...">
  <soap:Body>
    <GetUser>
       <UserId>123</UserId>
    </GetUser>
  </soap:Body>
</soap:Envelope>
```

## When to use SOAP?
*   **Banking & Financial Services**: Where transaction integrity (ACID) is non-negotiable.
*   **Legacy Integration**: connecting to old ERP or mainframe systems.
*   **Formal Contracts**: When you need a strict, enforceable contract (WSDL) between the client and server.

## Summary
*   **REST**: "Here is a webpage, figure it out." (Flexible, Easy)
*   **SOAP**: "Here is a legal contract, sign here." (Strict, Secure, Complex)
