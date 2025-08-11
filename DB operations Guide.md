# Database Operations Cheat Sheet (Mongoose & Sequelize)

## 1. Creating a Schema / Model

### MongoDB (Mongoose)

- Define a schema object with field names, types, and optional constraints (required, unique, default, etc.).
- Attach validation rules or custom validators.
- Create a model from the schema for performing CRUD operations.

**Common Options**:

- `type`: Data type (String, Number, Date, Boolean, ObjectId, etc.).
- `required`: Boolean or custom function for required fields.
- `unique`: Ensure unique values.
- `default`: Set default values.
- `enum`: Restrict field values to a set.
- `timestamps`: Automatically add `createdAt` and `updatedAt`.

### PostgreSQL (Sequelize)

- Define a model with attributes and their data types.
- Specify constraints (allowNull, unique, defaultValue, etc.).
- Sync the model with the database.

**Common Options**:

- `type`: Sequelize data type (STRING, INTEGER, DATE, BOOLEAN, etc.).
- `allowNull`: Boolean for NULL allowance.
- `defaultValue`: Default field value.
- `unique`: Ensure uniqueness.
- `validate`: Custom validation rules.
- `timestamps`: Automatic date tracking.

---

## 2. CRUD Operations

### Create

- Insert a new record/document into the collection/table.

Mongoose:

- Use `Model.create()` or `new Model().save()`.

Sequelize:

- Use `Model.create()`.

---

### Read

- Retrieve records/documents based on query/filter.

Mongoose:

- Use `Model.find()`, `Model.findOne()`, or `Model.findById()`.

Sequelize:

- Use `Model.findAll()` or `Model.findOne()`.

---

### Update

- Modify existing records/documents.

Mongoose:

- Use `Model.findByIdAndUpdate()` or `Model.updateMany()`.

Sequelize:

- Use `Model.update()` with `where` clause.

---

### Delete

- Remove records/documents.

Mongoose:

- Use `Model.findByIdAndDelete()` or `Model.deleteMany()`.

Sequelize:

- Use `Model.destroy()` with `where` clause.

---

## 3. Aggregation & Advanced Queries

### MongoDB Aggregation Pipeline

- Chain multiple stages: `$match`, `$group`, `$project`, `$sort`, `$limit`, `$lookup`, etc.
- Used for analytics and data transformation.

### PostgreSQL (Sequelize)

- Use `findAll` with attributes, `group`, `order`, and `include` for joins.
- For complex queries, use raw SQL via `sequelize.query()`.

---

## 4. Relationships

### Mongoose

- Use `ref` in schema for referencing another model (population).
- Example: `{ type: mongoose.Schema.Types.ObjectId, ref: 'User' }`.

### Sequelize

- Define associations:
  - `hasOne`, `belongsTo`, `hasMany`, `belongsToMany`.
- Supports eager and lazy loading of related records.

---

## 5. Transactions

### Mongoose

- Use `session` for transaction management with `.startSession()` and `.withTransaction()`.

### Sequelize

- Use `sequelize.transaction()` to wrap multiple operations atomically.

---

## 6. Indexing

### Mongoose

- Add indexes via schema (`schema.index({ field: 1 })`).
- Useful for query performance.

### Sequelize

- Add indexes via model definition or migrations.

---

## 7. Common Gotchas

- **Mongoose**: Always handle promises (async/await or `.then().catch()`).
- **Sequelize**: Always define `where` in updates/deletes to avoid affecting all rows.
- Keep models synced with DB schema in Sequelize (migrations recommended).
- Use environment variables for DB connection strings.
