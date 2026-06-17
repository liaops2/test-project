Fix: Resolve database connection pool exhaustion

This PR addresses the critical database connection issue by:
- Increasing connection pool size from 10 to 50
- Adding exponential backoff retry logic
- Implementing connection health checks
- Adding monitoring metrics for pool usage

Changes:
- src/database/pool.js: Updated pool configuration
- src/database/connection.js: Added retry logic
- tests/database.test.js: Added connection tests

Related to: #1
