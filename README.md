# pydbdev

**English** | [Русский](README.ru.md)

Hi! I'm **Vladislav Shivtsov**, a Senior PostgreSQL Database Developer with about 6 years of database experience.

I specialize in moving data and business logic from proprietary DBMS (SAP SQL Anywhere, MS SQL Server) to PostgreSQL, and in **proving the result is correct**: behavior-parity test suites on pytest and pgTAP, `plpgsql_check`, execution plan analysis. I have worked on a high-load OLTP system (up to a million orders a day, sharding, cross-site replication) and on a DWH built on Arenadata and Airflow. I own a task end to end: analysis and decomposition, code, tests, documentation and support.

## Now

**Senior Database Developer at [Centaur Software](https://centaursoftware.com.au/)** (Australia, remote, since Nov 2025): an international vendor of software for dental clinics.

- Migrating the database from **SAP SQL Anywhere 17 to PostgreSQL 17** (Linux) in a team of about 10 developers. I fully own my scope of 200+ procedures and functions: analysis, decomposition, coding, debugging, testing and documentation. I also read Java code and reimplement its logic in SQL.
- **1:1 porting**: PostgreSQL code must behave exactly like the original. No refactoring or "improvements"; every forced deviation is recorded as a decision.
- **Testing**: a separate pytest suite per object, **1500+ test cases**, my own helpers and data generators. Code that writes to tables is checked by a comparator that runs the same scenario on both databases and diffs the results. The tests have found dozens of discrepancies and defects in the original SQL Anywhere logic.
- **Integrations** implemented and tested: SMTP, Gmail API, Microsoft 365 (OAuth2), SFTP/FTP, SMS gateways, OTP, LDAP, JDBC mailing. For integration tests I wrote a fake SMTP server, an FTP test bench and an HTTP server mock.
- **Test performance**: cut some test runs from tens of minutes to tens of seconds (Cartesian products → JOIN, JOIN LATERAL and CTE, deterministic fixtures instead of large production tables).
- **Tooling**: a local DB developer environment with documentation, automated testing on Linux and Windows, `plpgsql_check`, `mypy`, `flake8`, pgCodeKeeper (repository vs. database diff, deployment, dependency search; filed bug reports upstream), pg_curl, pg_background.

## Previously

- **PSB Bank**, DWH developer, Arenadata (Greenplum), 2024–2025: moved business logic from MS SQL Server to Arenadata DB with loading procedures orchestrated by Apache Airflow DAGs; automated ETL processes (up to ~80% less manual work); sped up data marts and reporting queries by 40–70% via EXPLAIN ANALYZE.
- **Taxtelecom**, PostgreSQL / MS SQL developer (OLTP), 2021–2024: a high-load ordering system (taxi, delivery, services) with hundreds of thousands of orders a day and over a million at peaks; sharding, databases of hundreds of GB, several hundred objects in my domain. T-SQL and PL/pgSQL development, migrated data and logic from MS SQL to PostgreSQL, partitioning, trigger-based replication across 6–7 sites worldwide (Grafana monitoring), pgTAP unit tests, code review, query optimization.
- **ASGOR**, PostgreSQL developer, 2020–2021: rolled out a boxed product at 20–30 client companies, PostgreSQL setup, data migration from Excel, CSV, JSON and other DBMS.
- Earlier: implementation engineer at GetCourse and L2–L3 technical support at SKB Kontur.

## Open source

I mostly contribute to other projects: from time to time I send fixes and improvements to various repositories rather than keep my own code here.

## Tech stack

- **DBMS**: PostgreSQL 17, SAP SQL Anywhere 17, MS SQL Server, Greenplum / Arenadata DB
- **SQL**: PL/pgSQL, T-SQL, plpython3u, query optimization, partitioning, replication
- **Testing and quality**: pytest, pgTAP, plpgsql_check, mypy, flake8
- **Data engineering**: DWH, ETL, OLAP / OLTP, Apache Airflow
- **Extensions and tools**: pg_curl, pg_background, pg_timetable (familiar), pgCodeKeeper, DataGrip, DBeaver
- **Environment**: Python, Linux (Fedora, Ubuntu, Debian, Arch, Omarchy), bash, Git, GitHub, GitLab, Grafana, Proxmox VE, OpenWRT

---

### License

MIT: use the materials as you like, with a link to the author.
