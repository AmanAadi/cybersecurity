
# 🐞 Vulnerabilities Guide

## 1. Access Control (IDOR & Privilege Escalation)
*   **Concept:** Users act outside their intended permissions.
    *   *Vertical:* User becomes Admin.
    *   *Horizontal:* User A accesses User B's data (IDOR).
*   **Signs:** IDs in URLs (`?id=123`), sequential numbers, UUIDs.
*   **Testing Techniques:**
    *   Change ID parameters (e.g., `id=100` to `id=101`).
    *   Change HTTP Methods (POST → PUT → GET).
    *   Force browse to `/admin`.
    *   Manipulation of Cookies/JWTs (Swap session tokens).
    *   **Tool:** Use the "Autorize" Burp extension.
*   **Prevention:** Server-side validation of permission for every request. Do not rely on hidden UI elements.

## 2. Information Disclosure
*   **Concept:** Unintentional leakage of sensitive data (user info, tech stack details, source code).
*   **Where to find:**
    *   `robots.txt`, `.git` folders, backup files (`.bak`).
    *   Verbose error messages (Stack traces, SQL errors).
    *   Source code comments.
*   **Prevention:** Disable debugging in production, use generic error messages, strip comments.

## 3. Business Logic Vulnerabilities
*   **Concept:** Flaws in the design/workflow, not the code syntax. "Abusing the rules."
*   **Examples:**
    *   **Price Manipulation:** Changing a product price in the request.
    *   **Negative Quantity:** Ordering `-1` items to get a refund or reduce cart total.
    *   **Workflow Bypass:** Skipping the "Payment" step to reach "Order Confirmed."
    *   **Race Conditions:** Using a coupon twice simultaneously.
*   **Impact:** Financial loss, reputation damage.

## 4. Path Traversal (LFI)
*   **Concept:** Accessing files on the server that should be restricted.
*   **Payloads:**
    *   `../../../etc/passwd`
    *   `..\..\windows\win.ini`
    *   **Bypasses:** Double encoding (`%252e%252e%252f`), Null byte (`%00`).
*   **Prevention:** Validate input against a whitelist. Avoid passing user input directly to filesystem APIs.

## 5. Authentication Failures
*   **Concept:** Weaknesses in verifying user identity.
*   **Techniques:**
    *   **Brute Force:** Testing generic passwords.
    *   **Username Enumeration:** analyzing error messages ("User not found" vs "Wrong password").
    *   **2FA Bypass:** Force browsing to the page *after* 2FA, or manipulating status codes.
    *   **No Rate Limiting:** Attempting unlimited login tries.

## 6. SQL Injection (SQLi)
*   **Concept:** Untrusted user input interferes with database queries.
*   **Testing:**
    *   Input `'` to see if it causes an error.
    *   Auth Bypass: `' OR '1'='1`
*   **Prevention:** Use Prepared Statements (Parameterized Queries).

## 7. Cross-Site Scripting (XSS)
*   **Reflected:** Malicious script comes from the HTTP request (URL) and executes immediately.
*   **Stored:** Malicious script is saved in the database (e.g., Comments) and executes when others view it.
*   **DOM:** Vulnerability exists in client-side code.
*   **Payloads:**
    *   `<script>alert(1)</script>`
    *   `<img src=x onerror=alert(1)>`
*   **Prevention:** Output encoding and Input sanitization.
