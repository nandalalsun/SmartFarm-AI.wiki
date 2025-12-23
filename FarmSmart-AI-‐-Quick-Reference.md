## Supported Intents Summary

### Inventory (4)
| Intent | Description | Example Query |
|--------|-------------|---------------|
| `INVENTORY_CHECK_PRODUCT` | Check stock for specific product | "How many Flu Vaccine?" |
| `INVENTORY_LOW_STOCK` | Find low stock products | "Show products running low" |
| `INVENTORY_BY_CATEGORY` | List products by category | "Show all feed products" |
| `INVENTORY_ALL` | List all products | "Show all inventory" |

### Sales (5)
| Intent | Description | Example Query |
|--------|-------------|---------------|
| `SALES_TOTAL_BY_CUSTOMER` | Customer sales summary | "Total sales for John Doe?" |
| `SALES_TOTAL_BY_DATE_RANGE` | Sales in date range | "Sales from Jan 1 to Jan 31" |
| `SALES_BY_PRODUCT` | Product sales history | "How much eggs sold?" |
| `SALES_RECENT` | Recent transactions | "Show last 10 sales" |
| `SALES_DETAIL` | Detailed sale info | "Details of sale xyz-123" |

### Credit (3)
| Intent | Description | Example Query |
|--------|-------------|---------------|
| `CREDIT_BALANCE_CUSTOMER` | Customer credit balance | "What does Ramesh owe?" |
| `CREDIT_OVERDUE_ALL` | Overdue accounts | "Show overdue customers" |
| `CREDIT_SUMMARY` | Overall credit summary | "Give me credit summary" |

### Payments (3)
| Intent | Description | Example Query |
|--------|-------------|---------------|
| `PAYMENT_HISTORY_SALE` | Payment history for sale | "Payments for sale xyz" |
| `PAYMENT_SUMMARY_BY_METHOD` | Payment totals by method | "Cash payments this month?" |
| `PAYMENT_HISTORY_CUSTOMER` | Customer payment history | "John's payment history" |

### Customers (3)
| Intent | Description | Example Query |
|--------|-------------|---------------|
| `CUSTOMER_INFO` | Customer details | "Tell me about Ramesh" |
| `CUSTOMER_LIST_BY_TYPE` | Customers by type | "Show all farmers" |
| `CUSTOMER_LIST_ALL` | All customers | "List all customers" |

### Special (2)
| Intent | Description | Example Query |
|--------|-------------|---------------|
| `KNOWLEDGE_SEARCH` | Search poultry manuals (RAG) | "Treat Newcastle disease?" |
| `CLARIFICATION_NEEDED` | Query unclear | "Show me stuff" |

---

## Architecture Flow (Simplified)

```
User Query
    ↓
IntentClassifier (LLM → JSON)
    ↓
QueryPlanner (Java)
    ↓
SqlTemplateRegistry (Hardcoded SQL)
    ↓
PostgreSQL Database
    ↓
LLM (Natural Language Response)
    ↓
User
```

---

## Key Files

| File | Purpose |
|------|---------|
| `QueryIntent.java` | Enum with 20+ intents |
| `IntentClassifier.java` | LLM-based intent classifier |
| `SqlTemplateRegistry.java` | 18 hardcoded SQL templates |
| `QueryPlanner.java` | Deterministic query executor |
| `DatabaseTool.java` | LangChain4j tool (natural language input) |
| `AIConfig.java` | Bean configuration |

---

## Safety Guarantees

✅ LLM outputs JSON only (no SQL)  
✅ All SQL hardcoded in templates  
✅ Read-only queries (SELECT)  
✅ Named parameters (no injection)  
✅ Full audit logging  

---

## Example Conversation

**User:** "How many Flu Vaccine do we have?"

**Backend:**
```
Intent: INVENTORY_CHECK_PRODUCT
Entities: {productName: "Flu Vaccine"}
SQL: SELECT name, current_stock, unit FROM product WHERE LOWER(name) = LOWER(:productName)
Result: [{name: "Flu Vaccine", current_stock: 38, unit: "PIECE"}]
```

**AI Response:** "We currently have 38 pieces of Flu Vaccine in stock."

**No SQL in conversation!**

---

## Total Coverage

- **20 Intents** across 6 categories
- **18 SQL Templates** (some intents share templates)
- **100% Deterministic** query execution
- **0% SQL Hallucination** risk

---

For detailed documentation, see:
- [Complete AI Architecture](https://github.com/nandalalsun/SmartFarm-AI/wiki/FarmSmart-AI-%E2%80%90-Architecture)
- [README.md](https://github.com/nandalalsun/SmartFarm-AI/blob/main/README.md) - Project overview with AI section
