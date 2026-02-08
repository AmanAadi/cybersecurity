# 🧠 The Hacker Mindset

## Hackers question everything.
*   How do things work? 
*   What happens if I try "XYZ"?
*   "What did the developer consider when setting this up, and where might they have made a mistake?"

## Key Principles:
*   Humans make mistakes; developers think differently.
*   Understanding HTML, JavaScript, and CSS aids in creating Proof of Concepts (PoCs) and finding bypasses.
*   **Be curious and just try.**

## Bug Categories
*   **Technical Bugs:** CSRF, SSRF, XSS, RCE, SQLi.
*   **Non-Technical Bugs:** Access Control (IDOR), Information Disclosure, Business Logic Errors.


# 🎯 Methodology

## Choosing a Program
1.  **Stick to one program:** Don't switch constantly.
2.  **Scope:** Large scope = more assets to hack.
3.  **Age:** Newer programs may have more bugs; older ones are harder but might pay better.
4.  **Activity:** Check if the program is active and how they handle disclosures (are they professional?).
5.  **Platform:** Web apps are competitive; consider Mobile apps.

## Reporting
*   **Title:** Clear and impactful (e.g., "Attacker can steal funds via IDOR").
*   **Summary:** What asset is vulnerable and why.
*   **Steps to Reproduce:** Step-by-step instructions (POC).
*   **Impact:** Why does this matter? (Critical for higher bounties).
*   **Attachments:** Screenshots, videos, or scripts.

## Attack Strategy
**Focus on features, not just code.**
1.  **URL & Parameters:** IDs, variables, values.
2.  **CRUD Operations:** Create, Read, Update, Delete.
3.  **Input Fields:** Headers, cookies, forms (registration, checkout).
4.  **Logic:** Walk through the functionality. Can you skip a step? Can you access a resource you shouldn't?
