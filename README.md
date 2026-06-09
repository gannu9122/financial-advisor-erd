# financial-advisor-erd
Gannu
# Financial Advisor System ERD

## Entities

### FinancialAdvisor
- advisor_id (PK)
- first_name
- last_name
- email
- phone

### Client
- client_id (PK)
- advisor_id (FK)
- first_name
- last_name
- email
- phone

### Portfolio
- portfolio_id (PK)
- client_id (FK)

### Security
- security_id (PK)
- portfolio_id (FK)
- name
- category
- purchase_date
- purchase_price
- quantity

## Relationships
- FinancialAdvisor (1) -> (M) Client
- Client (1) -> (1) Portfolio
- Portfolio (1) -> (M) Security
