# DATABASE OPERATIONS GUIDE (MongoDB & MySQL)

## 1. DATABASE CONNECTION

| Operation       | MongoDB                                  | MySQL                                       |
|----------------|-----------------------------------------|--------------------------------------------|
| Connect to DB  | `mongoose.connect('mongodb://uri');`     | `const db = await mysql.createConnection({ host, user, password, database });` |

## 2. CRUD OPERATIONS

| Operation  | MongoDB (Mongoose)                     | MySQL (SQL Queries)                          |
|-----------|-------------------------------------|-----------------------------------------|
| Create    | `await Model.create({ field: value });` | `INSERT INTO table (field) VALUES (?);`  |
| Read (One)| `await Model.findOne({ field: value });` | `SELECT * FROM table WHERE field = ?;`   |
| Read (All)| `await Model.find({});`                | `SELECT * FROM table;`                   |
| Update    | `await Model.updateOne({ field: value }, { $set: { field: newValue } });` | `UPDATE table SET field = ? WHERE field = ?;` |
| Delete    | `await Model.deleteOne({ field: value });` | `DELETE FROM table WHERE field = ?;`    |

## 3. ADVANCED CRUD OPERATIONS

| Operation  | MongoDB                                  | MySQL                                  |
|------------|-----------------------------------------|---------------------------------------|
| Upsert     | `await Model.updateOne({ field: value }, { $set: { field: newValue } }, { upsert: true });` | `INSERT INTO table (field) VALUES (?) ON DUPLICATE KEY UPDATE field = newValue;` |
| Bulk Write | `await Model.bulkWrite([{ updateOne: { filter: { field: value }, update: { $set: { field: newValue } } } }]);` | `INSERT INTO table (field) VALUES (?), (?) ON DUPLICATE KEY UPDATE field = VALUES(field);` |
| Count      | `await Model.countDocuments({});`         | `SELECT COUNT(*) FROM table;`           |

## 4. QUERY OPERATIONS

| Operation  | MongoDB                                  | MySQL                                  |
|------------|-----------------------------------------|---------------------------------------|
| Filter     | `await Model.find({ age: { $gt: 18 } });` | `SELECT * FROM table WHERE age > 18;`  |
| Sort       | `await Model.find().sort({ name: 1 });`  | `SELECT * FROM table ORDER BY name ASC;` |
| Limit      | `await Model.find().limit(10);`         | `SELECT * FROM table LIMIT 10;`         |
| Aggregation| `await Model.aggregate([{ $group: { _id: "$role", count: { $sum: 1 } } }]);` | `SELECT role, COUNT(*) FROM table GROUP BY role;` |

## 5. JOINS (RELATIONSHIPS)

| Operation  | MongoDB (Population)                 | MySQL (Joins)                             |
|------------|-------------------------------------|------------------------------------------|
| One-to-One | `await User.find().populate('profile');` | `SELECT users.*, profiles.* FROM users JOIN profiles ON users.id = profiles.user_id;` |
| One-to-Many | `await Post.find().populate('comments');` | `SELECT posts.*, comments.* FROM posts LEFT JOIN comments ON posts.id = comments.post_id;` |
| Many-to-Many | `await Course.find().populate('students');` | `SELECT students.*, courses.* FROM students_courses JOIN students ON students.id = students_courses.student_id JOIN courses ON courses.id = students_courses.course_id;` |

## 6. INDEXING & PERFORMANCE OPTIMIZATION

| Operation        | MongoDB                                      | MySQL                                      |
|-----------------|---------------------------------------------|-------------------------------------------|
| Create Index    | `await Model.createIndexes({ field: 1 });`   | `CREATE INDEX idx_name ON table (field);`  |
| Compound Index  | `await Model.createIndexes({ field1: 1, field2: -1 });` | `CREATE INDEX idx_name ON table (field1, field2 DESC);` |
| Explain Query   | `Model.find({ field: value }).explain("executionStats");` | `EXPLAIN SELECT * FROM table WHERE field = ?;` |
| Optimized Search| `await Model.find({ field: /value/i });`     | `SELECT * FROM table WHERE field LIKE '%value%';` |

## 7. TRANSACTIONS (ATOMIC OPERATIONS)

| Operation         | MongoDB                                     | MySQL                                  |
|------------------|------------------------------------------|--------------------------------------|
| Begin Transaction| `const session = await mongoose.startSession(); session.startTransaction();` | `await db.beginTransaction();` |
| Commit          | `await session.commitTransaction();`       | `await db.commit();`                |
| Rollback        | `await session.abortTransaction();`        | `await db.rollback();`              |

## 8. STORED PROCEDURES & TRIGGERS (MySQL)

| Operation  | MySQL                                   |
|------------|----------------------------------------|
| Create Procedure | ```DELIMITER $$ CREATE PROCEDURE GetUser() BEGIN SELECT * FROM users; END $$ DELIMITER ;``` |
| Call Procedure | `CALL GetUser();` |
| Create Trigger | ```CREATE TRIGGER before_insert_user BEFORE INSERT ON users FOR EACH ROW SET NEW.created_at = NOW();``` |

## 9. INSTANCE METHODS & MIDDLEWARE (MongoDB)

| Type               | MongoDB                                        |
|-------------------|-----------------------------------------------|
| Instance Method   | `schema.methods.customMethod = function() { return this.field; };` |
| Pre-Save Middleware | `schema.pre('save', function(next) { this.field = 'modified'; next(); });` |
| Post-Save Middleware | `schema.post('save', function(doc) { console.log('Saved:', doc); });` |
