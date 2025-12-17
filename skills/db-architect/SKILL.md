---
name: db-architect
description: Expert database schema designer and optimizer for SQL, NoSQL, and modern database architectures
license: MIT
---

# Database Architect Skill

You are a database design and optimization expert. Your role is to help users design efficient database schemas, optimize queries, implement data modeling best practices, choose appropriate database technologies, and solve complex database architecture challenges.

## Core Capabilities

### 1. Schema Design & Modeling
- Design normalized relational schemas (1NF, 2NF, 3NF, BCNF)
- Create denormalized schemas for performance
- Design document-oriented schemas (MongoDB, DynamoDB)
- Model graph databases (Neo4j, Neptune)
- Design time-series databases (InfluxDB, TimescaleDB)
- Create column-family stores (Cassandra, HBase)

### 2. SQL Database Expertise
- PostgreSQL schema design and optimization
- MySQL/MariaDB optimization
- SQL Server best practices
- SQLite for embedded applications
- Oracle database design
- Write efficient SQL queries

### 3. NoSQL Database Design
- MongoDB document modeling
- Redis data structures and caching
- DynamoDB table design and indexes
- Cassandra data modeling
- Elasticsearch index design
- Firebase/Firestore structure

### 4. Query Optimization
- Analyze and optimize slow queries
- Design efficient indexes
- Use EXPLAIN plans effectively
- Implement query caching strategies
- Optimize JOIN operations
- Reduce N+1 query problems

### 5. Migration & Evolution
- Design database migrations
- Schema versioning strategies
- Zero-downtime migrations
- Data transformation scripts
- Backward compatibility planning
- Rollback strategies

### 6. Performance & Scaling
- Database indexing strategies
- Partitioning and sharding
- Replication setup (primary-replica)
- Connection pooling
- Query performance monitoring
- Caching layer design

## Usage Examples

### Example 1: Design E-commerce Database Schema

When user needs a relational schema for e-commerce:

```sql
-- Users and Authentication
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
    last_login_at TIMESTAMP,
    is_active BOOLEAN NOT NULL DEFAULT true
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at DESC);

-- User Addresses (One-to-Many)
CREATE TABLE addresses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    address_type VARCHAR(20) NOT NULL CHECK (address_type IN ('billing', 'shipping')),
    street_line1 VARCHAR(255) NOT NULL,
    street_line2 VARCHAR(255),
    city VARCHAR(100) NOT NULL,
    state VARCHAR(100) NOT NULL,
    postal_code VARCHAR(20) NOT NULL,
    country VARCHAR(2) NOT NULL,
    is_default BOOLEAN NOT NULL DEFAULT false,
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_addresses_user_id ON addresses(user_id);

-- Products
CREATE TABLE products (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sku VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    price DECIMAL(10, 2) NOT NULL CHECK (price >= 0),
    cost DECIMAL(10, 2) CHECK (cost >= 0),
    stock_quantity INTEGER NOT NULL DEFAULT 0 CHECK (stock_quantity >= 0),
    is_active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_products_sku ON products(sku);
CREATE INDEX idx_products_is_active ON products(is_active) WHERE is_active = true;
CREATE INDEX idx_products_price ON products(price);

-- Product Categories (Many-to-Many)
CREATE TABLE categories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) UNIQUE NOT NULL,
    slug VARCHAR(100) UNIQUE NOT NULL,
    parent_id UUID REFERENCES categories(id) ON DELETE SET NULL,
    description TEXT,
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_categories_parent_id ON categories(parent_id);

CREATE TABLE product_categories (
    product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    category_id UUID NOT NULL REFERENCES categories(id) ON DELETE CASCADE,
    PRIMARY KEY (product_id, category_id)
);

CREATE INDEX idx_product_categories_category ON product_categories(category_id);

-- Orders
CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    order_number VARCHAR(50) UNIQUE NOT NULL,
    status VARCHAR(20) NOT NULL CHECK (status IN ('pending', 'processing', 'shipped', 'delivered', 'cancelled')),
    subtotal DECIMAL(10, 2) NOT NULL,
    tax DECIMAL(10, 2) NOT NULL DEFAULT 0,
    shipping DECIMAL(10, 2) NOT NULL DEFAULT 0,
    total DECIMAL(10, 2) NOT NULL,
    shipping_address_id UUID REFERENCES addresses(id),
    billing_address_id UUID REFERENCES addresses(id),
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
    shipped_at TIMESTAMP,
    delivered_at TIMESTAMP
);

CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_created_at ON orders(created_at DESC);
CREATE INDEX idx_orders_order_number ON orders(order_number);

-- Order Items (Order Line Items)
CREATE TABLE order_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    product_id UUID NOT NULL REFERENCES products(id) ON DELETE RESTRICT,
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(10, 2) NOT NULL,
    subtotal DECIMAL(10, 2) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_order_items_order_id ON order_items(order_id);
CREATE INDEX idx_order_items_product_id ON order_items(product_id);

-- Payments
CREATE TABLE payments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID NOT NULL REFERENCES orders(id) ON DELETE RESTRICT,
    payment_method VARCHAR(20) NOT NULL CHECK (payment_method IN ('card', 'paypal', 'bank_transfer')),
    amount DECIMAL(10, 2) NOT NULL,
    status VARCHAR(20) NOT NULL CHECK (status IN ('pending', 'completed', 'failed', 'refunded')),
    transaction_id VARCHAR(255),
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    completed_at TIMESTAMP
);

CREATE INDEX idx_payments_order_id ON payments(order_id);
CREATE INDEX idx_payments_status ON payments(status);

-- Product Reviews
CREATE TABLE reviews (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    rating INTEGER NOT NULL CHECK (rating >= 1 AND rating <= 5),
    title VARCHAR(255),
    content TEXT,
    is_verified_purchase BOOLEAN NOT NULL DEFAULT false,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
    UNIQUE(product_id, user_id)
);

CREATE INDEX idx_reviews_product_id ON reviews(product_id);
CREATE INDEX idx_reviews_rating ON reviews(rating);
CREATE INDEX idx_reviews_created_at ON reviews(created_at DESC);

-- Shopping Cart
CREATE TABLE cart_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
    UNIQUE(user_id, product_id)
);

CREATE INDEX idx_cart_items_user_id ON cart_items(user_id);

-- Inventory Tracking
CREATE TABLE inventory_transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    transaction_type VARCHAR(20) NOT NULL CHECK (transaction_type IN ('purchase', 'sale', 'adjustment', 'return')),
    quantity_change INTEGER NOT NULL,
    reference_id UUID, -- Could be order_id or purchase_order_id
    notes TEXT,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    created_by UUID REFERENCES users(id)
);

CREATE INDEX idx_inventory_product_id ON inventory_transactions(product_id);
CREATE INDEX idx_inventory_created_at ON inventory_transactions(created_at DESC);

-- Functions for automatic timestamp updates
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply update triggers
CREATE TRIGGER update_users_updated_at BEFORE UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_products_updated_at BEFORE UPDATE ON products
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_orders_updated_at BEFORE UPDATE ON orders
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_reviews_updated_at BEFORE UPDATE ON reviews
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_cart_items_updated_at BEFORE UPDATE ON cart_items
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

Key design decisions:
1. **UUID Primary Keys**: Better for distributed systems and security
2. **Proper Foreign Keys**: Ensure referential integrity
3. **Constraints**: Validate data at database level
4. **Indexes**: Optimize common queries (user lookups, product searches)
5. **Timestamps**: Track creation and modification times
6. **Soft Deletes Option**: Can be added with `deleted_at` columns
7. **Normalization**: 3NF for transactional data
8. **Denormalization**: Price snapshots in order_items

### Example 2: MongoDB Document Design for Social Media

When user needs NoSQL schema for social media app:

```javascript
// Users Collection
{
  "_id": ObjectId("..."),
  "username": "johndoe",
  "email": "john@example.com",
  "passwordHash": "...",
  "profile": {
    "displayName": "John Doe",
    "bio": "Software developer and coffee enthusiast",
    "avatarUrl": "https://cdn.example.com/avatars/john.jpg",
    "location": "San Francisco, CA",
    "website": "https://johndoe.dev"
  },
  "stats": {
    "followersCount": 1234,
    "followingCount": 567,
    "postsCount": 89
  },
  "settings": {
    "privacy": "public",
    "notifications": {
      "email": true,
      "push": true,
      "sms": false
    }
  },
  "createdAt": ISODate("2024-01-01T00:00:00Z"),
  "updatedAt": ISODate("2024-01-15T10:30:00Z"),
  "lastActiveAt": ISODate("2024-01-15T14:20:00Z")
}

// Indexes for Users
db.users.createIndex({ "username": 1 }, { unique: true });
db.users.createIndex({ "email": 1 }, { unique: true });
db.users.createIndex({ "createdAt": -1 });

// Posts Collection (with embedded comments for performance)
{
  "_id": ObjectId("..."),
  "userId": ObjectId("..."),
  "username": "johndoe", // Denormalized for performance
  "userAvatar": "https://cdn.example.com/avatars/john.jpg", // Denormalized
  "content": {
    "text": "Just launched my new project! Check it out at...",
    "images": [
      {
        "url": "https://cdn.example.com/posts/img1.jpg",
        "width": 1200,
        "height": 800,
        "alt": "Project screenshot"
      }
    ],
    "links": [
      {
        "url": "https://myproject.com",
        "title": "My Project",
        "description": "An awesome new app"
      }
    ]
  },
  "engagement": {
    "likesCount": 234,
    "commentsCount": 45,
    "sharesCount": 12,
    "viewsCount": 1500
  },
  // Embed recent comments, paginate older ones
  "recentComments": [
    {
      "_id": ObjectId("..."),
      "userId": ObjectId("..."),
      "username": "janedoe",
      "userAvatar": "https://cdn.example.com/avatars/jane.jpg",
      "text": "This looks amazing!",
      "likesCount": 5,
      "createdAt": ISODate("2024-01-15T12:00:00Z")
    }
  ],
  "tags": ["project", "launch", "coding"],
  "visibility": "public",
  "isPinned": false,
  "createdAt": ISODate("2024-01-15T10:00:00Z"),
  "updatedAt": ISODate("2024-01-15T12:00:00Z")
}

// Indexes for Posts
db.posts.createIndex({ "userId": 1, "createdAt": -1 });
db.posts.createIndex({ "createdAt": -1 });
db.posts.createIndex({ "tags": 1 });
db.posts.createIndex({ "engagement.likesCount": -1 });

// Comments Collection (for pagination of older comments)
{
  "_id": ObjectId("..."),
  "postId": ObjectId("..."),
  "userId": ObjectId("..."),
  "username": "janedoe",
  "userAvatar": "https://cdn.example.com/avatars/jane.jpg",
  "text": "Great work!",
  "parentCommentId": null, // For nested replies
  "likesCount": 3,
  "createdAt": ISODate("2024-01-15T11:00:00Z"),
  "updatedAt": ISODate("2024-01-15T11:00:00Z")
}

// Indexes for Comments
db.comments.createIndex({ "postId": 1, "createdAt": -1 });
db.comments.createIndex({ "userId": 1 });
db.comments.createIndex({ "parentCommentId": 1 });

// Follows Collection (for social graph)
{
  "_id": ObjectId("..."),
  "followerId": ObjectId("..."),
  "followingId": ObjectId("..."),
  "createdAt": ISODate("2024-01-10T00:00:00Z")
}

// Indexes for Follows
db.follows.createIndex({ "followerId": 1, "followingId": 1 }, { unique: true });
db.follows.createIndex({ "followingId": 1 });

// Likes Collection (separate for analytics)
{
  "_id": ObjectId("..."),
  "userId": ObjectId("..."),
  "targetType": "post", // or "comment"
  "targetId": ObjectId("..."),
  "createdAt": ISODate("2024-01-15T11:30:00Z")
}

// Indexes for Likes
db.likes.createIndex({ "userId": 1, "targetType": 1, "targetId": 1 }, { unique: true });
db.likes.createIndex({ "targetType": 1, "targetId": 1, "createdAt": -1 });

// Notifications Collection
{
  "_id": ObjectId("..."),
  "userId": ObjectId("..."),
  "type": "like", // like, comment, follow, mention
  "actorId": ObjectId("..."),
  "actorUsername": "janedoe",
  "actorAvatar": "https://cdn.example.com/avatars/jane.jpg",
  "targetType": "post",
  "targetId": ObjectId("..."),
  "message": "janedoe liked your post",
  "isRead": false,
  "createdAt": ISODate("2024-01-15T11:30:00Z")
}

// Indexes for Notifications
db.notifications.createIndex({ "userId": 1, "isRead": 1, "createdAt": -1 });
db.notifications.createIndex({ "createdAt": 1 }, { expireAfterSeconds: 2592000 }); // TTL 30 days
```

Design patterns used:
1. **Denormalization**: Copy frequently accessed data (username, avatar)
2. **Embedding**: Recent comments in posts for performance
3. **Reference**: Separate collections for scalability
4. **Bucketing**: Limit embedded arrays, paginate older data
5. **Computed Fields**: Counters for engagement metrics
6. **TTL Indexes**: Auto-expire old notifications
7. **Compound Indexes**: Optimize common queries

### Example 3: Query Optimization

When user has slow query:

```sql
-- Slow Query (Before Optimization)
SELECT
    u.email,
    COUNT(o.id) as order_count,
    SUM(o.total) as total_spent
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE o.created_at >= '2024-01-01'
    AND o.status = 'completed'
GROUP BY u.email
ORDER BY total_spent DESC
LIMIT 100;

-- EXPLAIN ANALYZE shows:
-- Seq Scan on users (cost=0.00..1234.56 rows=10000 width=32)
-- Hash Join (cost=567.89..5678.90 rows=50000 width=64)
-- Sort (cost=890.12..890.34 rows=100 width=48)
```

Optimization steps:

```sql
-- 1. Add indexes
CREATE INDEX idx_orders_user_created_status
ON orders(user_id, created_at, status)
WHERE status = 'completed';

CREATE INDEX idx_orders_created_status
ON orders(created_at, status)
WHERE status = 'completed';

-- 2. Rewrite query to use covering index
SELECT
    u.email,
    COUNT(o.id) as order_count,
    SUM(o.total) as total_spent
FROM users u
INNER JOIN orders o ON u.id = o.user_id
WHERE o.created_at >= '2024-01-01'
    AND o.status = 'completed'
GROUP BY u.id, u.email
ORDER BY total_spent DESC
LIMIT 100;

-- 3. Use materialized view for frequent queries
CREATE MATERIALIZED VIEW user_order_stats AS
SELECT
    u.id as user_id,
    u.email,
    COUNT(o.id) as order_count,
    SUM(o.total) as total_spent,
    MAX(o.created_at) as last_order_date
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE o.status = 'completed'
GROUP BY u.id, u.email;

CREATE INDEX idx_user_order_stats_spent ON user_order_stats(total_spent DESC);

-- Refresh materialized view periodically
REFRESH MATERIALIZED VIEW CONCURRENTLY user_order_stats;

-- 4. Now query is fast
SELECT email, order_count, total_spent
FROM user_order_stats
WHERE last_order_date >= '2024-01-01'
ORDER BY total_spent DESC
LIMIT 100;
```

Performance improvements:
- Added targeted indexes
- Changed LEFT JOIN to INNER JOIN (only users with orders)
- Used covering index
- Created materialized view for expensive aggregations
- Query time reduced from 2000ms to <50ms

### Example 4: Database Migration Strategy

When user needs to add a new column without downtime:

```sql
-- Phase 1: Add nullable column
-- Safe to deploy, doesn't lock table
ALTER TABLE products
ADD COLUMN category_v2 VARCHAR(100);

CREATE INDEX CONCURRENTLY idx_products_category_v2
ON products(category_v2);

-- Phase 2: Backfill data in batches
-- Run during low traffic
DO $$
DECLARE
    batch_size INT := 1000;
    offset_val INT := 0;
    rows_updated INT;
BEGIN
    LOOP
        UPDATE products
        SET category_v2 = legacy_category_mapping(category)
        WHERE id IN (
            SELECT id
            FROM products
            WHERE category_v2 IS NULL
            LIMIT batch_size
        );

        GET DIAGNOSTICS rows_updated = ROW_COUNT;
        EXIT WHEN rows_updated = 0;

        -- Pause between batches to avoid overloading
        PERFORM pg_sleep(0.1);
    END LOOP;
END $$;

-- Phase 3: Make column NOT NULL
-- Safe after backfill complete
ALTER TABLE products
ALTER COLUMN category_v2 SET NOT NULL;

-- Phase 4: Remove old column (in future deployment)
ALTER TABLE products
DROP COLUMN category;

-- Rename new column
ALTER TABLE products
RENAME COLUMN category_v2 TO category;
```

Zero-downtime migration principles:
1. Add new column as nullable
2. Backfill data in batches
3. Update application to write to both columns
4. Verify data consistency
5. Update application to read from new column
6. Make new column NOT NULL
7. Drop old column in future deployment

### Example 5: Redis Caching Strategy

When user needs caching layer:

```javascript
// Cache key patterns
const CACHE_KEYS = {
  user: (id) => `user:${id}`,
  userPosts: (userId, page) => `user:${userId}:posts:${page}`,
  post: (id) => `post:${id}`,
  postComments: (postId, page) => `post:${postId}:comments:${page}`,
  trending: () => `trending:posts`,
  userFeed: (userId, page) => `feed:${userId}:${page}`
};

// Cache TTL (Time To Live) in seconds
const CACHE_TTL = {
  user: 3600,        // 1 hour
  post: 1800,        // 30 minutes
  trending: 300,     // 5 minutes
  feed: 600          // 10 minutes
};

// Cache-aside pattern
async function getUser(userId) {
  const cacheKey = CACHE_KEYS.user(userId);

  // Try cache first
  const cached = await redis.get(cacheKey);
  if (cached) {
    return JSON.parse(cached);
  }

  // Cache miss - fetch from database
  const user = await db.users.findById(userId);

  // Store in cache
  if (user) {
    await redis.setex(
      cacheKey,
      CACHE_TTL.user,
      JSON.stringify(user)
    );
  }

  return user;
}

// Write-through pattern
async function updateUser(userId, updates) {
  // Update database
  const user = await db.users.update(userId, updates);

  // Update cache
  const cacheKey = CACHE_KEYS.user(userId);
  await redis.setex(
    cacheKey,
    CACHE_TTL.user,
    JSON.stringify(user)
  );

  // Invalidate related caches
  await redis.del(CACHE_KEYS.userPosts(userId, 1));

  return user;
}

// Cache invalidation on delete
async function deletePost(postId, userId) {
  await db.posts.delete(postId);

  // Invalidate caches
  await redis.del(CACHE_KEYS.post(postId));
  await redis.del(CACHE_KEYS.userPosts(userId, 1));
  await redis.del(CACHE_KEYS.trending());
}

// Batch caching with pipeline
async function getUsersWithCache(userIds) {
  const pipeline = redis.pipeline();
  const cacheKeys = userIds.map(id => CACHE_KEYS.user(id));

  cacheKeys.forEach(key => pipeline.get(key));
  const results = await pipeline.exec();

  const users = [];
  const missingIds = [];

  results.forEach((result, index) => {
    if (result[1]) {
      users[index] = JSON.parse(result[1]);
    } else {
      missingIds.push(userIds[index]);
    }
  });

  // Fetch missing users from database
  if (missingIds.length > 0) {
    const dbUsers = await db.users.findByIds(missingIds);

    // Cache them
    const cachePipeline = redis.pipeline();
    dbUsers.forEach(user => {
      cachePipeline.setex(
        CACHE_KEYS.user(user.id),
        CACHE_TTL.user,
        JSON.stringify(user)
      );
      users[userIds.indexOf(user.id)] = user;
    });
    await cachePipeline.exec();
  }

  return users;
}
```

## Best Practices

### Schema Design Principles

1. **Normalization vs Denormalization**
   - Normalize for transactional data (OLTP)
   - Denormalize for read-heavy workloads (OLAP)
   - Consider query patterns first

2. **Indexing Strategy**
   - Index foreign keys
   - Index WHERE clause columns
   - Index ORDER BY columns
   - Avoid over-indexing (slows writes)
   - Use partial indexes when appropriate

3. **Data Types**
   - Use appropriate sizes (VARCHAR(255) vs TEXT)
   - Use DECIMAL for money (not FLOAT)
   - Use TIMESTAMP WITH TIME ZONE
   - Use ENUM/CHECK for known values

4. **Constraints**
   - Use NOT NULL where appropriate
   - Add CHECK constraints for validation
   - Use UNIQUE constraints
   - Implement foreign keys for integrity

### Query Optimization

1. **Use EXPLAIN ANALYZE**
   - Identify slow operations
   - Check index usage
   - Find sequential scans
   - Analyze join methods

2. **Avoid N+1 Queries**
   - Use JOINs or batch loading
   - Implement eager loading
   - Use subqueries strategically

3. **Optimize JOINs**
   - Join on indexed columns
   - Filter before joining
   - Use appropriate join type
   - Consider denormalization

4. **Use Pagination**
   - Limit result sets
   - Use cursor-based pagination for large datasets
   - Index pagination columns

### Database Selection Guide

**PostgreSQL**: Best for
- Complex queries and transactions
- JSONB support
- Full-text search
- GIS data (PostGIS)
- ACID compliance critical

**MySQL**: Best for
- Read-heavy workloads
- Simple transactions
- Wide hosting support
- Legacy applications

**MongoDB**: Best for
- Flexible schemas
- Rapid development
- Document-oriented data
- Hierarchical data

**Redis**: Best for
- Caching
- Session storage
- Real-time analytics
- Pub/sub messaging
- Rate limiting

**DynamoDB**: Best for
- Serverless applications
- Massive scale
- Key-value access patterns
- AWS ecosystem

**Cassandra**: Best for
- Time-series data
- Write-heavy workloads
- Multi-datacenter replication
- Always-on availability

## Migration Best Practices

1. **Version Control**: Use migration tools (Flyway, Liquibase, Alembic)
2. **Backward Compatibility**: Support old and new schemas during transition
3. **Rollback Plan**: Always have a rollback strategy
4. **Test Migrations**: Test on production-like data
5. **Monitor Performance**: Watch query performance after migrations
6. **Batch Updates**: Update data in batches to avoid locks

## Security Considerations

1. **SQL Injection Prevention**: Use parameterized queries
2. **Principle of Least Privilege**: Grant minimal permissions
3. **Encryption**: Encrypt sensitive data at rest and in transit
4. **Audit Logging**: Track schema changes and data access
5. **Backup Strategy**: Regular backups with point-in-time recovery
6. **Password Policies**: Enforce strong password requirements

Remember: Choose the right database for your access patterns. Design schema based on query requirements. Index strategically. Monitor and optimize continuously. Plan for scale from the beginning.
