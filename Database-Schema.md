### User
|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|image_url|string|---|
|username|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|

### Teams
|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|name|string|not null, indexed|

### Team Memberships
|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|team_id|integer|not null, foreign key (references teams), indexed|
|member_id|integer|not null, foreign key (references users), indexed|

### Projects
|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|creator_id|integer|not null, foreign key (references users), indexed|
|team_id|integer|not null, foreign key (references teams), indexed|
|name|string|not null, indexed|
|description|text|---|
|privacy|boolean|default (false)|

### Tasks
|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|project_id|integer|not null, foreign key (references projects), indexed|
|assignee_id|integer|not null, foreign key (references users), indexed|
|name|string|not null, indexed|
|body|text|---|
|due_date|datetime|---|
