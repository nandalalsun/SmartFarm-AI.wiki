## 💡 Key Business Logic & Improvements

This section details the core logic used to handle different business flows within the FarmSmart AI application.

### 1. Customer Segmentation (`customer_type`)
To handle the diverse nature of farm transactions, customers are divided into three specific categories. This allows the AI to perform "Segmented Analysis."

*   **Farmer:** 
    *   **Role:** Production partners.
    *   **Transactions:** Usually involves providing them with input materials like **Chicks, Feed, and Medicine**.
    *   **AI Insight:** "Which farmer has the highest feed-to-meat conversion ratio?"
*   **Butcher:** 
    *   **Role:** Bulk buyers/Wholesalers.
    *   **Transactions:** Purchasing **Fresh Meat and Eggs** in large quantities.
    *   **AI Insight:** "Which butcher is my most consistent revenue generator?"
*   **Retail/Walk-in:** 
    *   **Role:** One-time or occasional consumers.
    *   **Transactions:** Small quantities, typically **Cash Only**.
    *   **Business Rule:** The system restricts Credit Sales for this type by default.

### 2. Intelligent Product Categorization (`category`)
Products are tagged by category to separate "Inputs" (what you give to farmers) from "Outputs" (what you sell for profit).

| Category | Typical Unit | Description |
| :--- | :--- | :--- |
| **FEED** | Bags | Growth and maintenance nutrition for poultry. |
| **MEDICINE** | Bottles/Vials | Healthcare and vaccinations. |
| **LIVE_CHICK** | Count | Day-old chicks or pullets. |
| **MEAT/EGGS** | KG/Tray | Final products sold to butchers and retail. |

> **AI Smart Feature:** By categorizing products, the RAG system can detect anomalies. For example, if a *Butcher* (meat buyer) suddenly tries to buy *Medicine*, the system flags this for review.

### 3. Credit Risk Management (`credit_limit`)
To protect the farm's cash flow, the `credit_limit` attribute is enforced at the database and backend level.

*   **Logic:** Before a `payment_type: CREDIT` sale is finalized, the Java backend calculates:
    `current_total_balance + new_sale_amount <= credit_limit`
*   **Automation:** If a customer exceeds this limit, the AI assistant can automatically suggest "Cash Only" for the current transaction or prompt for a partial payment of old debts.

### 4. Financial Tracking (Credit Ledger)
Unlike a simple "amount owed" field, the `CREDIT_LEDGER` provides a full audit trail:
*   **Partial Payments:** Tracks when a customer pays back in small installments.
*   **Overdue Alerts:** The `status` field (PAID/PARTIAL/OVERDUE) allows the AI to generate weekly debt collection reports automatically.