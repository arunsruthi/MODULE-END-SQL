# MODULE-END-SQL
##  SQL

Structured Query Language (SQL) is the standard language used to interact with relational database management systems. It allows users and applications to define database structures, store and retrieve records, update or remove information, group data for summaries, and manage access permissions.

### Data Definition Language (DDL)
DDL commands manage the blueprint and structure of database objects such as tables, schemas, views, and indexes. Creating a table establishes column names, data types, and integrity rules (such as primary keys, foreign keys, uniqueness, and not-null constraints). Modifying or removing structures changes how data can be stored and enforced.

### Data Manipulation Language (DML)
DML commands handle the actual data records inside tables. They cover reading existing records, inserting new records, updating field values in existing rows, and deleting unwanted rows. Because DML operates directly on stored data, precision with filtering conditions is essential to avoid unintended changes.

### Data Control Language (DCL)
DCL commands govern security and access rights. Database administrators use these controls to grant or revoke specific permissions—such as reading, inserting, updating, or administering objects—to individual users or roles according to the principle of least privilege.

### Transaction Control Language (TCL)
TCL commands coordinate groups of operations so they behave as a single logical unit of work. Transactions follow ACID properties (Atomicity, Consistency, Isolation, Durability), allowing a series of changes to be permanently saved together or completely rolled back if an error or unexpected condition occurs halfway through.

---

## Data Cleaning Concepts

Real-world datasets frequently contain inconsistencies that affect reporting accuracy and join reliability. Data cleaning in SQL focuses on making values uniform, predictable, and trustworthy before analysis or downstream processing.

* **Text Standardization:** Removing leading or trailing spaces and normalizing letter casing (such as lowercase emails or consistent title formatting) prevents mismatching values that look identical to humans.
* **Handling Missing Values (`NULL`):** A `NULL` represents missing or unknown data rather than zero or an empty string. Cleaning workflows decide whether to keep `NULL`s, substitute sensible defaults, or exclude incomplete records.
* **Duplicate Resolution:** Duplicate records can inflate counts, sums, and averages. Cleaning involves identifying what defines a duplicate entity and retaining the canonical record while removing redundant copies.
* **Format Normalization:** Inconsistent punctuation, symbols, or formatting in identifiers like phone numbers or postal codes can be standardized to a single expected pattern.

---

## Schema Changes: `ALTER` and `DROP`

### Modifying Structure with `ALTER`
Schema evolution is common as applications grow. `ALTER` commands adjust the design of an existing database object—such as adding a new attribute, changing a column's data type or size, renaming a field, or removing an obsolete column—while preserving the existing table when compatible. Some type or constraint changes may require careful planning if existing data does not fit the new rules.

### Removing Objects with `DROP`
`DROP` commands permanently remove an entire database object—such as a table, view, index, or database—along with its definition and associated data. Because this action is destructive and typically cannot be undone by a simple command, it requires caution, backups, and verification of dependent objects.

## Summarizing and Filtering: `GROUP BY` and `HAVING`

### Grouping Records with `GROUP BY`
`GROUP BY` organizes rows that share common values in one or more columns into summary buckets. Once records are grouped, aggregate concepts—such as counting items, calculating totals, finding averages, or identifying minimum and maximum values—apply to each group rather than individual rows.

### Filtering Groups with `HAVING`
While row-level filters restrict individual records before grouping takes place, `HAVING` applies conditions to the grouped results after aggregation has occurred. This distinction is important whenever a filter depends on a summarized metric (such as a group count or average) rather than a single row's column value.
