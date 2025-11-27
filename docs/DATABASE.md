# Database Options

Reference guide for database selection across projects.

## Relational (SQL)

| Database | Type | Best For |
|----------|------|----------|
| **PostgreSQL** | Open-source | General purpose, extensible, JSON support, rock-solid |
| **SQLite** | Embedded | Local apps, testing, single-file databases |
| **MySQL/MariaDB** | Open-source | Web apps, read-heavy workloads |
| **CockroachDB** | Distributed SQL | Horizontal scaling with SQL compatibility |

---

## Document (NoSQL)

| Database | Type | Best For |
|----------|------|----------|
| **MongoDB** | Document store | Flexible schemas, JSON-like documents |
| **RavenDB** | Document store | .NET ecosystem, ACID transactions |
| **CouchDB** | Document store | Offline-first, sync capabilities |

---

## Key-Value / Cache

| Database | Type | Best For |
|----------|------|----------|
| **Redis** | In-memory | Caching, sessions, pub/sub, queues |
| **DragonflyDB** | In-memory | Redis-compatible, better performance |
| **RocksDB** | Embedded | High-performance embedded key-value |

---

## Time-Series

| Database | Type | Best For |
|----------|------|----------|
| **TimescaleDB** | PostgreSQL extension | Time-series with SQL familiarity |
| **QuestDB** | Native | High-speed ingestion, financial/IoT data |
| **InfluxDB** | Native | Metrics, monitoring, IoT |

---

## Graph

| Database | Type | Best For |
|----------|------|----------|
| **Neo4j** | Native graph | Relationship-heavy data, recommendations |
| **Memgraph** | Native graph | Real-time graph analytics |
| **DGraph** | Distributed graph | GraphQL-native, horizontal scaling |

---

## Embedded / Analytical

| Database | Type | Best For |
|----------|------|----------|
| **DuckDB** | Embedded OLAP | Local analytics, columnar, fast aggregations |
| **SQLite** | Embedded OLTP | Simple persistence, single-user apps |
| **SurrealDB** | Multi-model | Document + graph + SQL in one (Rust-based) |

---

## Vector (AI/ML)

| Database | Type | Best For |
|----------|------|----------|
| **Milvus** | Vector DB | Similarity search, embeddings, AI apps |
| **Chroma** | Vector DB | LLM applications, simple API |
| **Qdrant** | Vector DB | Neural search, recommendations (Rust-based) |

---

## Cloud / Managed Services

| Database | Provider | Best For |
|----------|----------|----------|
| **Amazon RDS** | AWS | Managed PostgreSQL, MySQL, MariaDB |
| **Amazon Aurora** | AWS | High-performance managed MySQL/PostgreSQL |
| **Amazon DynamoDB** | AWS | Fully managed NoSQL, low-latency |
| **Amazon ElastiCache** | AWS | Managed Redis/Memcached |
| **Amazon Timestream** | AWS | Serverless time-series |
| **Amazon Neptune** | AWS | Managed graph database |
| **Supabase** | Hosted | PostgreSQL with realtime + auth |

---

## Notable Mentions

| Database | Description |
|----------|-------------|
| **TiDB** | MySQL-compatible distributed SQL |
| **ClickHouse** | Column-oriented for analytics |
| **ScyllaDB** | Cassandra-compatible, high throughput |
| **Snowflake** | Cloud data warehouse |
| **Databricks** | Unified analytics platform |

---

## Selection Criteria

### Choose SQL When:
- Data has clear relationships and structure
- ACID compliance is required
- Complex queries with JOINs are common
- Data integrity is critical

### Choose NoSQL When:
- Schema flexibility is needed
- Horizontal scaling is a priority
- Working with unstructured/semi-structured data
- High write throughput required

### Choose Embedded When:
- Single-user or local applications
- Minimal infrastructure overhead
- Testing and development
- Edge/IoT deployments

---

## References

- [DB-Engines Ranking](https://db-engines.com/en/ranking)
- [Database trends of 2025](https://www.baremon.eu/database-trends-of-2025/)
- [SQL or NoSQL in 2025](https://weld.app/blog/sql-or-nosql-databases-which-one-is-best-for-storing-data-in-your-organisation)
- [NoSQL vs SQL Comparison](https://hackr.io/blog/nosql-vs-sql)
