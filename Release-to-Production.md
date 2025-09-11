## RACI Matrix – Release to Production

| Step / Task                              | Product Owner / PM | QA Lead / QA Eng | Tech Lead / Dev Lead | DevOps / Release Manager | Team Members |
|------------------------------------------|--------------------|------------------|-----------------------|--------------------------|--------------|
| Release planning                         | **A/R**            | C                | C                     | C                        | I            |
| Confirm development completion           | I                  | C                | **A/R**               | C                        | R            |
| Quality verification (testing)           | I                  | **A/R**          | C                     | C                        | R            |
| Risk & known bugs assessment             | C                  | **A/R**          | R                     | I                        | I            |
| Infrastructure & deployment preparation  | I                  | I                | C                     | **A/R**                  | I            |
| Final Go/No-Go decision                  | **A/R**            | C                | C                     | C                        | I            |
| Production deployment                    | I                  | I                | I                     | **A/R**                  | I            |
| Post-release monitoring                  | **A**              | R                | R                     | R                        | I            |

---

### Legend:
- **R (Responsible)** – performs the task  
- **A (Accountable)** – has final responsibility  
- **C (Consulted)** – consulted / provides confirmation  
- **I (Informed)** – is only informed  
