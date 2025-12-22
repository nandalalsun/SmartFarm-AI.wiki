## 👁️ AI Vision Module (Phase 3)

### Technology
*   **Engine:** Ollama
*   **Model:** `llama3.2-vision` (Multimodal)
*   **Format:** Image-to-JSON via Base64 encoding.

### Integration Strategy
1.  **Stateless Extraction:** The AI does not save to the DB directly. It acts as an "Intelligent Data Entry Clerk."
2.  **User-in-the-loop:** The React UI presents a "Review Screen" after extraction. This ensures that even if the AI misreads a "7" as a "1", the farmer can correct it before the financial ledger is updated.
3.  **Storage:** Raw images are stored in AWS S3, and the URI is linked to the `BILL_IMAGE` table for future audit.