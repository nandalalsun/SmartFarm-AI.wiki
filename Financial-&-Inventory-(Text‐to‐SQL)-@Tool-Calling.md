## 🧠 Phase 4: Smart Business Ask (The AI Brain)

With Phase 4 implemented, the farmer can ask the app natural language questions. The system uses a hybrid of **Text-to-SQL** (for numbers) and **Vector RAG** (for manuals).

### Example Questions the AI can handle:

#### 📊 Financial & Inventory (Text-to-SQL)
*   "Show me the top 3 customers who owe the most credit."
*   "What was my total profit for the month of December?"
*   "Which products are low in stock (less than 10 units)?"
*   "How much money is currently tied up in 'FEED' inventory?"

#### 🌡️ Poultry Management (Vector RAG)
*   "I uploaded a poultry manual; what are the symptoms of Gumboro disease?"
*   "Based on the feed chart, how much should I feed 500 broiler chicks in their second week?"
*   "What is the recommended temperature for a brooding house?"

### How it works:
1.  **Intent Detection:** The Java backend receives a string. It decides: "Is this a math question or a knowledge question?"
2.  **SQL Generation:** If math, it writes a SQL query, runs it on PostgreSQL, and summarizes the answer.
3.  **Vector Retrieval:** If knowledge, it searches the `pgvector` table for similar text chunks from your uploaded manuals and summarizes the answer.