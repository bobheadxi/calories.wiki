These are our database schemas:

Using relational database

**USERS:**
- `user_id`: `bigserial`
- `max_cal`: `bigint`
- `timezone`: `int`
- `name`: `string(char[256])`

**ENTRIES:**
- `fuser_id`: `bigserial`
- `time`: `bigint` - in epoch time in milliseconds
- `item`: `string(char[256])`
- `calories`: `bigint`
....carbs, protein, etc.