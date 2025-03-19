# Guide for Implementing APIFeatures (Query Filtering, Sorting, Pagination) in Express.js

## 1. Purpose of APIFeatures
The `APIFeatures` utility class is designed to enhance API queries by adding:

- **Filtering** (basic & advanced)
- **Sorting** (single & multiple fields)
- **Field Limiting** (selecting specific fields)
- **Pagination** (dividing results into pages)

It allows flexible and optimized querying for database models, particularly in **MongoDB with Mongoose**.

---

## 2. Create the APIFeatures Class
The class takes two parameters:

- `query` → The database query object.
- `queryString` → The query parameters from the request.

```javascript
class APIFeatures {
  constructor(query, queryString) {
    this.query = query;
    this.queryString = queryString;
  }
```

---

## 3. Filtering Data
- Removes pagination, sorting, and limiting parameters before filtering.
- Converts operators (`gte`, `gt`, `lte`, `lt`) to MongoDB syntax (`$gte`, `$gt`, etc.).

```javascript
  filter() {
    const queryObj = { ...this.queryString };
    const excludedFields = ['page', 'sort', 'limit', 'fields'];
    excludedFields.forEach((el) => delete queryObj[el]);

    let queryStr = JSON.stringify(queryObj);
    queryStr = queryStr.replace(/\b(gte|gt|lte|lt)\b/g, (match) => `$${match}`);

    this.query = this.query.find(JSON.parse(queryStr));
    return this;
  }
```

---

## 4. Sorting Results
- Allows sorting by fields (e.g., `sort=price`).
- Allows multiple fields (e.g., `sort=price,-rating` for descending order).

```javascript
  sort() {
    if (this.queryString.sort) {
      const sortBy = this.queryString.sort.split(',').join(' ');
      this.query = this.query.sort(sortBy);
    } else {
      this.query = this.query.sort('-createdAt'); // Default: newest first
    }
    return this;
  }
```

---

## 5. Limiting Returned Fields
- Selects specific fields to reduce response size (`fields=name,price`).
- Excludes fields like `__v` by default.

```javascript
  limitFields() {
    if (this.queryString.fields) {
      const fields = this.queryString.fields.split(',').join(' ');
      this.query = this.query.select(fields);
    } else {
      this.query = this.query.select('-__v'); // Exclude metadata
    }
    return this;
  }
```

---

## 6. Paginating Results
- Uses `page` and `limit` to divide results into pages.
- Skips records based on page number.

```javascript
  paginate() {
    const page = this.queryString.page * 1 || 1;
    const limit = this.queryString.limit * 1 || 100;
    const skip = (page - 1) * limit;

    this.query = this.query.skip(skip).limit(limit);
    return this;
  }
}
```

---

## 7. Export the Class
Save the file as `apiFeatures.js` in a `utils/` directory.

```javascript
module.exports = APIFeatures;
```

---

## 8. Implement APIFeatures in a Controller
Use it in your route handlers to apply filtering, sorting, field limiting, and pagination.

```javascript
const APIFeatures = require('../utils/apiFeatures');

exports.getAllItems = async (req, res, next) => {
  try {
    const features = new APIFeatures(Model.find(), req.query)
      .filter()
      .sort()
      .limitFields()
      .paginate();

    const items = await features.query;

    res.status(200).json({
      status: 'success',
      results: items.length,
      data: {
        items,
      },
    });
  } catch (err) {
    next(err);
  }
};
```

---

## 9. Example API Calls
Assuming your API is running on `http://localhost:3000/api/items`, you can test:

✅ **Filter by price (greater than 50)**  
`http://localhost:3000/api/items?price[gte]=50`

✅ **Sort by name in ascending order**  
`http://localhost:3000/api/items?sort=name`

✅ **Sort by price (ascending) and rating (descending)**  
`http://localhost:3000/api/items?sort=price,-rating`

✅ **Select only name and price fields**  
`http://localhost:3000/api/items?fields=name,price`

✅ **Paginate (Page 2, 10 results per page)**  
`http://localhost:3000/api/items?page=2&limit=10`
