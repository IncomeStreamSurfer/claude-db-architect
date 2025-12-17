# Database Architect - Claude Code Plugin

Expert database schema designer and optimizer for Claude Code.

## Overview

Database Architect transforms Claude into a database design specialist that can help you design efficient schemas, optimize queries, choose appropriate database technologies, implement data modeling best practices, and solve complex database architecture challenges.

## Features

- **Schema Design**: Create normalized and denormalized schemas for SQL and NoSQL databases
- **Query Optimization**: Analyze and optimize slow queries with indexes and query rewrites
- **Database Selection**: Choose the right database technology for your use case
- **Migration Strategies**: Design zero-downtime migrations and schema evolution
- **Performance Tuning**: Implement caching, partitioning, sharding, and replication
- **Data Modeling**: Design relational, document, graph, and time-series databases
- **Index Strategy**: Create efficient indexes for optimal query performance
- **Security Best Practices**: Implement encryption, access control, and audit logging

## Installation

### As a Claude Code Plugin

1. Clone this repository to your Claude plugins directory:
   ```bash
   git clone https://github.com/IncomeStreamSurfer/claude-db-architect.git ~/.claude/plugins/db-architect
   ```

2. The plugin will be automatically detected by Claude Code.

### As a Standalone Skill

Copy the `skills/db-architect/SKILL.md` file to your project's `.claude/skills/` directory.

## Usage

Activate the Database Architect skill when working with databases:

```
Use the db-architect skill to design a database schema for my e-commerce platform
```

Or let Claude automatically detect database-related tasks:

```
I need to optimize this slow query that's taking 5 seconds
```

## Example Workflows

### Design Database Schema

```
Design a PostgreSQL schema for a social media application with users, posts, comments, and follows
```

Database Architect will:
1. Analyze requirements and relationships
2. Create normalized table structures
3. Define primary and foreign keys
4. Add appropriate constraints
5. Design efficient indexes
6. Include timestamps and soft deletes
7. Add database triggers if needed

### Optimize Slow Query

```
This query is taking 3 seconds. Help me optimize it: SELECT * FROM orders WHERE user_id = 123 AND created_at > '2024-01-01'
```

Database Architect will:
1. Analyze the query with EXPLAIN
2. Identify missing indexes
3. Suggest compound indexes
4. Rewrite query if needed
5. Add covering indexes
6. Recommend query caching
7. Show performance comparison

### Design NoSQL Schema

```
Design a MongoDB schema for a real-time chat application
```

Database Architect will:
1. Design document structure
2. Implement denormalization strategies
3. Plan for embedded vs referenced data
4. Create efficient indexes
5. Design for scalability
6. Handle time-series data
7. Optimize for read/write patterns

### Plan Database Migration

```
I need to add a new column to a table with 10 million rows without downtime
```

Database Architect will:
1. Design multi-phase migration
2. Add column as nullable first
3. Backfill data in batches
4. Plan application changes
5. Make column NOT NULL later
6. Create rollback strategy
7. Monitor performance impact

### Implement Caching Strategy

```
Design a Redis caching layer for my application
```

Database Architect will:
1. Define cache key patterns
2. Set appropriate TTL values
3. Implement cache-aside pattern
4. Handle cache invalidation
5. Use batch operations
6. Design for cache misses
7. Monitor cache hit rates

## Best Practices

Database Architect teaches and implements:

- **Normalization**: 3NF for transactional data, denormalize for performance
- **Indexing**: Index foreign keys, WHERE clauses, and ORDER BY columns
- **Data Types**: Use appropriate types (DECIMAL for money, UUID for IDs)
- **Constraints**: Enforce data integrity at database level
- **Query Optimization**: Use EXPLAIN ANALYZE, avoid N+1 queries
- **Migration Safety**: Zero-downtime deployments, rollback plans
- **Security**: Parameterized queries, least privilege, encryption

## Supported Databases

### Relational (SQL)
- PostgreSQL
- MySQL/MariaDB
- SQL Server
- SQLite
- Oracle
- CockroachDB

### Document Stores
- MongoDB
- CouchDB
- Firestore
- DynamoDB (document mode)

### Key-Value Stores
- Redis
- Memcached
- DynamoDB
- Etcd

### Graph Databases
- Neo4j
- Amazon Neptune
- ArangoDB

### Time-Series
- InfluxDB
- TimescaleDB
- Prometheus

### Column-Family
- Cassandra
- HBase
- ScyllaDB

## Common Use Cases

### E-commerce Platform

Design schemas for:
- Product catalog
- Shopping cart
- Order management
- Payment processing
- Inventory tracking
- Customer reviews

### Social Media Application

Design schemas for:
- User profiles
- Posts and comments
- Social graph (follows)
- Notifications
- Real-time feeds
- Media storage

### SaaS Application

Design schemas for:
- Multi-tenancy
- User authentication
- Subscription billing
- Feature flags
- Analytics events
- Audit logs

### Analytics Platform

Design schemas for:
- Event tracking
- User behavior
- Time-series data
- Aggregated metrics
- Report generation

## Performance Optimization

### Indexing Strategies

- **B-Tree Indexes**: Default for equality and range queries
- **Partial Indexes**: Index subset of rows for efficiency
- **Covering Indexes**: Include all columns needed by query
- **Composite Indexes**: Multi-column indexes for complex queries
- **Full-Text Indexes**: Search text content efficiently

### Query Optimization Techniques

1. **Use EXPLAIN ANALYZE**: Understand query execution
2. **Avoid SELECT ***: Request only needed columns
3. **Filter Early**: WHERE clauses before JOINs
4. **Use JOINs**: Instead of multiple queries
5. **Pagination**: LIMIT and OFFSET or cursor-based
6. **Batch Operations**: Reduce round trips

### Caching Strategies

- **Cache-Aside**: Application manages cache
- **Write-Through**: Update cache on write
- **Write-Behind**: Async cache updates
- **Read-Through**: Cache loads data automatically
- **Refresh-Ahead**: Preload cache before expiry

### Scaling Strategies

- **Vertical Scaling**: Increase server resources
- **Read Replicas**: Distribute read load
- **Sharding**: Partition data across servers
- **Connection Pooling**: Reuse database connections
- **Query Caching**: Cache query results

## Migration Tools

### Schema Migration Tools

- **Flyway** (Java): Version control for database schemas
- **Liquibase** (Java): Database-independent migrations
- **Alembic** (Python): SQLAlchemy migrations
- **TypeORM** (Node.js): TypeScript migrations
- **Prisma** (Node.js): Modern ORM with migrations
- **Rails Migrations** (Ruby): Active Record migrations

### Migration Best Practices

1. Version control all migrations
2. Test on production-like data
3. Support rollbacks
4. Monitor performance after migrations
5. Plan for zero downtime
6. Use batch updates for large tables
7. Maintain backward compatibility

## Security Best Practices

### Access Control

- Grant minimal necessary privileges
- Use role-based access control (RBAC)
- Separate read and write users
- Rotate credentials regularly
- Audit access logs

### Data Protection

- Encrypt sensitive data at rest
- Use TLS for data in transit
- Hash passwords with bcrypt/Argon2
- Implement row-level security
- PII data masking

### SQL Injection Prevention

- Use parameterized queries
- Validate and sanitize input
- Use ORM safely
- Least privilege principle
- Regular security audits

## Monitoring & Observability

### Key Metrics

- Query response time
- Slow query log
- Connection pool usage
- Cache hit rate
- Replication lag
- Disk I/O
- CPU and memory usage

### Tools

- **PostgreSQL**: pg_stat_statements, pg_stat_activity
- **MySQL**: PERFORMANCE_SCHEMA, slow query log
- **MongoDB**: Profiler, explain()
- **Redis**: INFO command, MONITOR
- **Third-party**: Datadog, New Relic, Prometheus

## Troubleshooting

Database Architect can help debug:

- Slow queries
- Deadlocks
- Connection pool exhaustion
- Replication lag
- Disk space issues
- Index bloat
- N+1 query problems
- Cache invalidation issues

## Advanced Topics

### Database Sharding

Partition strategies:
- **Range-based**: Shard by ID ranges
- **Hash-based**: Shard by hash of key
- **Geographic**: Shard by region
- **List-based**: Shard by specific values

### Replication

Types:
- **Primary-Replica**: Read scaling
- **Multi-Primary**: Write scaling
- **Cascade**: Replicas of replicas
- **Synchronous**: Strong consistency
- **Asynchronous**: Better performance

### Partitioning

Partition types:
- **Range**: Partition by value ranges
- **List**: Partition by discrete values
- **Hash**: Even distribution
- **Composite**: Combine strategies

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## License

MIT License - see LICENSE file for details

## Author

Created by IncomeStreamSurfer

## Support

For issues or questions:
- Open an issue on GitHub
- Consult the SKILL.md documentation
- Ask Claude with the db-architect skill activated

---

**Note**: Database Architect provides expert guidance for all major database technologies. It helps you make informed decisions based on your specific requirements and access patterns.
