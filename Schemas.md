These are our database schemas:

Using relational database

**USERS:**
- user_id: bigserial
- max_cal: bigint

**ENTRIES:**
- f_user_id: bigserial
- item: string(char[256])
- time: bigint
- calories: bigint
....carbs, protein, etc.

