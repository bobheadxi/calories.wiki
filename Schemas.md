These are our database schemas:

Using relational database

**USERS:**
- user_id: bigserial
- max_cal: bigint

**ENTRIES:**
- fuser_id: bigserial
- time: bigint
- item: string(char[256])
- calories: bigint
....carbs, protein, etc.
