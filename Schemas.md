These are our database schemas:

**`USERS`:**

| Name  | Column | Description |
| ------------- | ------------- | ------------- |
| user_id  | text  | Facebook ID of this user. Use for sending messages. |
| max_cal  | integer  | The desired daily calorie limit for this user. |
| timezone  | timezone  | Timezone of user (e.g. -8 for Vancouver). |
| name | text | The first name of this user. |

**`ENTRIES`:**

| Name  | Column | Description |
| ------------- | ------------- | ------------- |
| fuser_id  | text  | Facebook ID associated with this entry, linked to `USERS`. |
| time  | bigint  | The time this entry was added (epoch time in milliseconds). |
| item  | text  | The content associated with this entry (e.g. cookie) |
| calories | integer | The caloric worth of this entry (positive for food, negative for exercise). |