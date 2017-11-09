These are our database schemas:

Use relational database: Table1 for ID, Table2 for food entry, Table3 for exercise, use foreign ID to match to table 1



**USER:**
user_id: long
cal_in: int
cal_out: int

**FOOD:**
f_user_id: long
entry_id: long 
food_item: string(char[256])
time: long
comcalories:int
....carbs, protein, etc.

**EXERCISE **
f_user_id: long
entry_id: long 
exercise_item: string(char[256])
calories: int
time: long