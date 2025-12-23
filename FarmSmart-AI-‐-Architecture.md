## Table of Contents
1. [Overview](#overview)
2. [Architecture Principles](#architecture-principles)
3. [System Flow](#system-flow)
4. [Component Details](#component-details)
5. [Supported Intents](#supported-intents)
6. [SQL Template Registry](#sql-template-registry)
7. [Security & Safety](#security--safety)
8. [Example Conversations](#example-conversations)
9. [API Reference](#api-reference)

---

## Overview

FarmSmart AI uses an **intent-driven architecture** that eliminates SQL hallucination by separating intent classification (LLM) from query execution (Java). This ensures:

- ✅ **Zero SQL hallucination** - LLM never generates SQL
- ✅ **Deterministic queries** - Same intent = same SQL template
- ✅ **ERP-safe operations** - All queries are read-only
- ✅ **Full auditability** - Complete query logging
- ✅ **Data integrity** - No fabricated or mixed-up data

### Technology Stack

| Layer | Technology |
|-------|------------|
| **LLM** | Ollama (Llama 3.2) |
| **AI Framework** | LangChain4j |
| **Backend** | Java 21, Spring Boot 3.x |
| **Database** | PostgreSQL 16 + pgvector |
| **Query Engine** | NamedParameterJdbcTemplate |

---

## Architecture Principles

### 1. Separation of Concerns

```
LLM decides WHAT (intent classification)
Java decides HOW (query execution)
SQL never comes from LLM
```

### 2. Intent-Driven Design

Every user query is classified into one of **20+ predefined intents**. Each intent maps to exactly one hardcoded SQL template.

### 3. Immutable SQL Templates

All SQL queries are:
- Hardcoded in `SqlTemplateRegistry`
- SELECT-only (no INSERT/UPDATE/DELETE)
- Using named parameters (`:paramName`)
- NULL-safe with proper projections
- Reviewed and version-controlled

---

## System Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant AssistantController
    participant DatabaseTool
    participant IntentClassifier
    participant LLM
    participant QueryPlanner
    participant SqlTemplateRegistry
    participant Database
    
    User->>Frontend: "How many Flu Vaccine?"
    Frontend->>AssistantController: POST /api/assistant/chat
    AssistantController->>DatabaseTool: queryDatabase(description)
    DatabaseTool->>IntentClassifier: classify(query)
    IntentClassifier->>LLM: Classification prompt
    LLM-->>IntentClassifier: JSON: {intent, entities}
    IntentClassifier-->>DatabaseTool: IntentRequest
    DatabaseTool->>QueryPlanner: execute(intentRequest)
    QueryPlanner->>SqlTemplateRegistry: getTemplate(intent)
    SqlTemplateRegistry-->>QueryPlanner: QueryTemplate
    QueryPlanner->>Database: Execute SQL with params
    Database-->>QueryPlanner: Results
    QueryPlanner-->>DatabaseTool: QueryResult
    DatabaseTool->>LLM: Format results
    LLM-->>DatabaseTool: Natural language
    DatabaseTool-->>AssistantController: Response
    AssistantController-->>Frontend: JSON response
    Frontend-->>User: "We have 38 pieces..."
```

---

## Component Details

### IntentClassifier

**Location:** `com.farmsmart.backend.ai.intent.IntentClassifier`

**Purpose:** Uses LLM to classify user queries into structured intents with entity extraction.

**Input:** Natural language query (String)

**Output:** `IntentRequest` with:
- `QueryIntent` enum value
- `Map<String, Object>` of extracted entities
- Original query for audit

**Example:**
```java
Input: "How many Flu Vaccine do we have?"
Output: IntentRequest {
  intent: INVENTORY_CHECK_PRODUCT,
  entities: { "productName": "Flu Vaccine" },
  originalQuery: "How many Flu Vaccine do we have?"
}
```

**Key Features:**
- LLM outputs JSON only (no SQL)
- Extracts entities (product names, customer names, dates, etc.)
- Returns `CLARIFICATION_NEEDED` if query is ambiguous
- Returns `UNKNOWN` if no intent matches

---

### QueryPlanner

**Location:** `com.farmsmart.backend.ai.query.QueryPlanner`

**Purpose:** Deterministic query execution engine that maps intents to SQL templates.

**Input:** `IntentRequest`

**Output:** `QueryResult` with:
- Executed SQL string (for audit)
- List of result rows
- Execution timestamp
- Result count

**Process:**
1. Validate intent has a template
2. Get SQL template from registry
3. Validate required parameters are present
4. Execute query with named parameters
5. Return structured results

**Safety Checks:**
- Parameter validation before execution
- NULL-safe result handling
- Exception handling with detailed logging

---

### SqlTemplateRegistry

**Location:** `com.farmsmart.backend.ai.query.SqlTemplateRegistry`

**Purpose:** Central registry of all hardcoded SQL templates.

**Structure:**
```java
Map<QueryIntent, QueryTemplate>
```

**Template Format:**
```java
new QueryTemplate(
    "SELECT name, current_stock FROM product WHERE LOWER(name) = LOWER(:productName)",
    List.of("productName"),  // Required parameters
    "Check stock for a specific product"  // Description
)
```

**Total Templates:** 18 (covering 20 intents)

---

### DatabaseTool

**Location:** `com.farmsmart.backend.tools.DatabaseTool`

**Purpose:** LangChain4j tool that accepts natural language descriptions (NOT SQL).

**Old Method (Deprecated):**
```java
@Tool("Execute SQL query")
String executeQuery(String sql)  // ❌ REMOVED
```

**New Method:**
```java
@Tool("Query database with natural language")
String queryDatabase(String queryDescription)  // ✅ SAFE
```

**Flow:**
1. Receive natural language description
2. Classify intent via `IntentClassifier`
3. Execute via `QueryPlanner`
4. Format results as string
5. Return to LLM for natural language response

---

## Supported Intents

### Inventory Intents (4)

#### INVENTORY_CHECK_PRODUCT
- **Purpose:** Check stock for a specific product
- **Entities:** `productName` (String)
- **Example:** "How many Flu Vaccine do we have?"
- **SQL Template:**
```sql
SELECT name, current_stock, unit, category, selling_price, cost_price
FROM product
WHERE LOWER(name) = LOWER(:productName)
```

#### INVENTORY_LOW_STOCK
- **Purpose:** Find products below stock threshold
- **Entities:** `threshold` (Integer), `limit` (Integer)
- **Example:** "Show me products running low"
- **SQL Template:**
```sql
SELECT name, current_stock, unit, category
FROM product
WHERE current_stock < :threshold AND current_stock IS NOT NULL
ORDER BY current_stock ASC
LIMIT :limit
```

#### INVENTORY_BY_CATEGORY
- **Purpose:** List products in a category
- **Entities:** `category` (String: FEED/MEDICINE/LIVE_CHICK/MEAT/EGGS)
- **Example:** "Show me all feed products"
- **SQL Template:**
```sql
SELECT name, current_stock, unit, selling_price
FROM product
WHERE LOWER(category) = LOWER(:category)
ORDER BY name
```

#### INVENTORY_ALL
- **Purpose:** List all products
- **Entities:** None
- **Example:** "Show me all inventory"
- **SQL Template:**
```sql
SELECT name, current_stock, unit, category, selling_price, cost_price
FROM product
ORDER BY category, name
```

---

### Sales Intents (5)

#### SALES_TOTAL_BY_CUSTOMER
- **Purpose:** Get sales summary for a customer
- **Entities:** `customerName` (String)
- **Example:** "What are the total sales for John Doe?"
- **SQL Template:**
```sql
SELECT c.name as customer_name, COUNT(s.id) as total_sales,
       SUM(s.total_bill_amount) as total_amount,
       SUM(s.remaining_balance) as outstanding_balance
FROM sale s
JOIN customer c ON s.customer_id = c.id
WHERE LOWER(c.name) = LOWER(:customerName)
GROUP BY c.name
```

#### SALES_TOTAL_BY_DATE_RANGE
- **Purpose:** Get sales within a date range
- **Entities:** `dateFrom` (String, ISO format), `dateTo` (String, ISO format)
- **Example:** "Show me sales from January 1 to January 31"
- **SQL Template:**
```sql
SELECT DATE(s.created_at) as sale_date, COUNT(s.id) as total_sales,
       SUM(s.total_bill_amount) as total_amount,
       SUM(s.initial_paid_amount) as total_paid,
       SUM(s.remaining_balance) as total_outstanding
FROM sale s
WHERE s.created_at >= CAST(:dateFrom AS TIMESTAMP)
  AND s.created_at <= CAST(:dateTo AS TIMESTAMP)
GROUP BY DATE(s.created_at)
ORDER BY sale_date DESC
```

#### SALES_BY_PRODUCT
- **Purpose:** Get sales history for a product
- **Entities:** `productName` (String)
- **Example:** "How much eggs have we sold?"
- **SQL Template:**
```sql
SELECT p.name as product_name, SUM(si.quantity) as total_quantity,
       SUM(si.line_total) as total_revenue,
       COUNT(DISTINCT s.id) as number_of_sales
FROM sale_item si
JOIN product p ON si.product_id = p.id
JOIN sale s ON si.sale_id = s.id
WHERE LOWER(p.name) = LOWER(:productName)
GROUP BY p.name
```

#### SALES_RECENT
- **Purpose:** Get recent sales transactions
- **Entities:** `limit` (Integer)
- **Example:** "Show me the last 10 sales"
- **SQL Template:**
```sql
SELECT s.id, c.name as customer_name, s.total_bill_amount,
       s.payment_status, s.sale_channel, s.created_at
FROM sale s
JOIN customer c ON s.customer_id = c.id
ORDER BY s.created_at DESC
LIMIT :limit
```

#### SALES_DETAIL
- **Purpose:** Get detailed sale information
- **Entities:** `saleId` (String, UUID)
- **Example:** "Show me details of sale abc-123"
- **SQL Template:**
```sql
SELECT s.id as sale_id, c.name as customer_name,
       s.total_bill_amount, s.initial_paid_amount, s.remaining_balance,
       s.payment_status, s.sale_channel, s.created_at,
       p.name as product_name, si.quantity, si.unit_price, si.line_total
FROM sale s
JOIN customer c ON s.customer_id = c.id
LEFT JOIN sale_item si ON si.sale_id = s.id
LEFT JOIN product p ON si.product_id = p.id
WHERE s.id = CAST(:saleId AS UUID)
```

---

### Credit Intents (3)

#### CREDIT_BALANCE_CUSTOMER
- **Purpose:** Get credit balance for a customer
- **Entities:** `customerName` (String)
- **Example:** "What does Ramesh Farmer owe?"
- **SQL Template:**
```sql
SELECT c.name as customer_name, c.current_total_balance, c.credit_limit,
       COUNT(cl.id) as active_credits, SUM(cl.current_balance) as total_debt
FROM customer c
LEFT JOIN credit_ledger cl ON cl.customer_id = c.id AND cl.status = 'ACTIVE'
WHERE LOWER(c.name) = LOWER(:customerName)
GROUP BY c.id, c.name, c.current_total_balance, c.credit_limit
```

#### CREDIT_OVERDUE_ALL
- **Purpose:** List all overdue credit accounts
- **Entities:** `limit` (Integer)
- **Example:** "Show me overdue customers"
- **SQL Template:**
```sql
SELECT c.name as customer_name, cl.current_balance, cl.due_date,
       cl.original_debt, CURRENT_DATE - cl.due_date as days_overdue
FROM credit_ledger cl
JOIN customer c ON cl.customer_id = c.id
WHERE cl.status = 'ACTIVE' AND cl.due_date < CURRENT_DATE
ORDER BY cl.due_date ASC
LIMIT :limit
```

#### CREDIT_SUMMARY
- **Purpose:** Get overall credit summary
- **Entities:** None
- **Example:** "Give me a credit summary"
- **SQL Template:**
```sql
SELECT COUNT(DISTINCT cl.customer_id) as customers_with_credit,
       COUNT(cl.id) as total_active_credits,
       SUM(cl.current_balance) as total_outstanding,
       SUM(CASE WHEN cl.due_date < CURRENT_DATE THEN cl.current_balance ELSE 0 END) as overdue_amount,
       SUM(CASE WHEN cl.due_date >= CURRENT_DATE THEN cl.current_balance ELSE 0 END) as not_yet_due
FROM credit_ledger cl
WHERE cl.status = 'ACTIVE'
```

---

### Payment Intents (3)

#### PAYMENT_HISTORY_SALE
- **Purpose:** Get payment history for a sale
- **Entities:** `saleId` (String, UUID)
- **Example:** "Show payments for sale xyz-789"

#### PAYMENT_SUMMARY_BY_METHOD
- **Purpose:** Payment summary by method
- **Entities:** `dateFrom` (String), `dateTo` (String)
- **Example:** "How much was paid via cash this month?"

#### PAYMENT_HISTORY_CUSTOMER
- **Purpose:** Customer payment history
- **Entities:** `customerName` (String), `limit` (Integer)
- **Example:** "Show me John's payment history"

---

### Customer Intents (3)

#### CUSTOMER_INFO
- **Purpose:** Get customer details
- **Entities:** `customerName` (String)
- **Example:** "Tell me about customer Ramesh"

#### CUSTOMER_LIST_BY_TYPE
- **Purpose:** List customers by type
- **Entities:** `customerType` (String: FARMER/BUTCHER/RETAIL)
- **Example:** "Show me all farmers"

#### CUSTOMER_LIST_ALL
- **Purpose:** List all customers
- **Entities:** None
- **Example:** "Show me all customers"

---

### Special Intents (2)

#### KNOWLEDGE_SEARCH
- **Purpose:** Search poultry farming manuals (RAG)
- **Entities:** `query` (String)
- **Example:** "How to treat Newcastle disease?"
- **Note:** Uses `KnowledgeTool` with pgvector embeddings, not SQL

#### CLARIFICATION_NEEDED
- **Purpose:** Query is unclear or ambiguous
- **Example:** "Show me stuff"
- **Response:** AI asks for clarification

---

## SQL Template Registry

### Template Structure

Each template contains:
1. **SQL Query** - Hardcoded with named parameters
2. **Required Parameters** - List of parameter names
3. **Description** - Human-readable purpose

### Example Template

```java
templates.put(QueryIntent.INVENTORY_CHECK_PRODUCT, new QueryTemplate(
    """
    SELECT name, current_stock, unit, category, selling_price, cost_price
    FROM product
    WHERE LOWER(name) = LOWER(:productName)
    """,
    List.of("productName"),
    "Check stock level for a specific product by name"
));
```

### Template Rules

✅ **Must:**
- Use SELECT only (no INSERT/UPDATE/DELETE)
- Use named parameters (`:paramName`)
- Be NULL-safe
- Include proper JOINs where needed
- Use LOWER() for case-insensitive string matching

❌ **Must Not:**
- Use dynamic SQL concatenation
- Accept user input directly in SQL
- Perform write operations
- Use raw string interpolation

---

## Security & Safety

### Threat Model

| Threat | Mitigation |
|--------|------------|
| **SQL Injection** | Named parameters only, no string concatenation |
| **SQL Hallucination** | LLM outputs JSON only, never SQL |
| **Data Modification** | All templates are SELECT-only |
| **Unauthorized Access** | Spring Security + role-based access |
| **Data Leakage** | Proper WHERE clauses in all templates |

### Safety Guarantees

1. **No SQL from LLM**
   - LLM only outputs JSON: `{"intent": "...", "entities": {...}}`
   - IntentClassifier validates JSON structure
   - Invalid JSON → `CLARIFICATION_NEEDED`

2. **Deterministic Execution**
   - Same intent + same entities = same SQL
   - No randomness in query generation
   - Fully reproducible for debugging

3. **Parameter Validation**
   - QueryPlanner validates all required parameters exist
   - Type checking for entities
   - Throws exception if parameters missing

4. **Audit Trail**
   - All queries logged to console
   - Includes: intent, entities, SQL, results, timestamp
   - Future: Persistent audit log table

5. **Read-Only Operations**
   - All SQL templates are SELECT statements
   - No INSERT, UPDATE, DELETE, or DDL
   - Database user can be restricted to SELECT-only

---

## Example Conversations

### Example 1: Stock Check

**User:** "How many Flu Vaccine do we have?"

**Backend Logs:**
```
🤖 IntentClassifier: Classifying query: How many Flu Vaccine do we have?
✅ IntentClassifier: Classified as: INVENTORY_CHECK_PRODUCT
✅ IntentClassifier: Entities: {productName=Flu Vaccine}
🔧 QueryPlanner: Processing intent: INVENTORY_CHECK_PRODUCT
🔧 QueryPlanner: Executing SQL: SELECT name, current_stock, unit, category, selling_price, cost_price FROM product WHERE LOWER(name) = LOWER(:productName)
🔧 QueryPlanner: Parameters: {productName=Flu Vaccine}
✅ QueryPlanner: Query successful, returned 1 rows
✅ QueryPlanner: Results: [{name=Flu Vaccine, current_stock=38, unit=PIECE, ...}]
```

**AI Response:**
> "We currently have 38 pieces of Flu Vaccine in stock."

---

### Example 2: Credit Balance

**User:** "What does Ramesh Farmer owe?"

**Backend Logs:**
```
🤖 IntentClassifier: Classified as: CREDIT_BALANCE_CUSTOMER
✅ IntentClassifier: Entities: {customerName=Ramesh Farmer}
🔧 QueryPlanner: Executing SQL: SELECT c.name as customer_name, c.current_total_balance, c.credit_limit, COUNT(cl.id) as active_credits, SUM(cl.current_balance) as total_debt FROM customer c LEFT JOIN credit_ledger cl ON cl.customer_id = c.id AND cl.status = 'ACTIVE' WHERE LOWER(c.name) = LOWER(:customerName) GROUP BY c.id, c.name, c.current_total_balance, c.credit_limit
```

**AI Response:**
> "Ramesh Farmer has a credit balance of $2,800.00. His current available credit is $30,000.00 (credit limit). He has an outstanding debt of the same amount."

---

### Example 3: Ambiguous Query

**User:** "Show me stuff"

**Backend Logs:**
```
🤖 IntentClassifier: Classified as: CLARIFICATION_NEEDED
```

**AI Response:**
> "Could you please clarify what information you're looking for? For example, you can ask about inventory, sales, customer credit, or payment history."

---

## API Reference

### REST Endpoint

**URL:** `POST /api/assistant/chat`

**Request:**
```json
{
  "message": "How many Flu Vaccine do we have?"
}
```

**Response:**
```json
{
  "reply": "We currently have 38 pieces of Flu Vaccine in stock."
}
```

### Java API

#### IntentClassifier

```java
@Service
public class IntentClassifier {
    public IntentRequest classify(String userQuery)
}
```

#### QueryPlanner

```java
@Service
public class QueryPlanner {
    public QueryResult execute(IntentRequest intentRequest)
}
```

#### DatabaseTool

```java
@Component
public class DatabaseTool {
    @Tool("Query database with natural language")
    public String queryDatabase(String queryDescription)
}
```

---

## Performance Metrics

| Metric | Value |
|--------|-------|
| **Intent Classification** | ~500ms |
| **SQL Execution** | ~50ms |
| **LLM Response Generation** | ~10-20s |
| **Total Response Time** | ~10-20s |

*Note: Response time dominated by Ollama LLM inference on local hardware.*

---

## Future Enhancements

1. **Persistent Audit Logging**
   - Store all queries in `QueryAuditLog` table
   - Dashboard for query analytics

2. **Intent Coverage Expansion**
   - Add more specialized intents
   - Support complex date range parsing

3. **Caching Layer**
   - Cache frequent query results
   - Template compilation caching

4. **Monitoring & Alerts**
   - Track intent distribution
   - Alert on unknown intents
   - Performance monitoring

5. **Multi-language Support**
   - Intent classification in multiple languages
   - Localized responses

---

## Conclusion

FarmSmart AI's intent-driven architecture provides:

✅ **Zero SQL hallucination** - LLM never generates SQL  
✅ **ERP-safe operations** - All queries are read-only templates  
✅ **Full auditability** - Complete query logging  
✅ **Deterministic behavior** - Same intent = same SQL  
✅ **Data integrity** - No fabricated or mixed-up data  

This architecture is production-ready and ensures safe, reliable AI-powered business intelligence for poultry farm management.
