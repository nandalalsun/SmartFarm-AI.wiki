To maintain a "Professional Farmer" experience, the History module follows these UX rules:

### 1. The "Peak-don't-Leave" Principle
Farmers often need to check multiple bills quickly. Instead of page navigation, we use a **Side Drawer** for details. This keeps the main list visible and reduces "Back Button" fatigue.

### 2. Status Color Coding
*   🟢 **Success (Fully Paid):** Transaction complete.
*   🟡 **Warning (Partial):** Money is still on the table. Follow up required.
*   🔴 **Alert (Unpaid):** Critical debt.
*   🔵 **Info (Purchase):** Outgoing money for inventory.

### 3. Essential "Deep Details" for Sales
Every Sale detail view must display:
1.  **Who:** Customer type and phone (clickable for WhatsApp).
2.  **What:** Every item sold, including the price *at that specific moment*.
3.  **When:** Not just the sale date, but the **Payment Timeline** showing when partial payments were made.
4.  **Proof:** A direct link to the scanned bill image stored in S3.