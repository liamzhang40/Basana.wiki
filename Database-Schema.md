### User
|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|membership_id|integer|foreign key (references team memberships), indexed|
|image_url|string|---|
|username|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|

### Projects
|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|creator_id|integer|not null, foreign key (references users), indexed|
|project_name|string|not null, indexed|
|description|text|---|
|privacy|boolean|default (false)|

### Tasks
|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|project_id|integer|not null, foreign key (references projects), indexed|
|task_name|string|not null, indexed|
|body|text|---|
|due_date|datetime|---|

### Teams
|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|project_id|integer|not null, foreign key (references projects), indexed|
|membership_id|integer|not null, foreign key (references team memberships), indexed|

### Team Memberships
|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|team_id|integer|not null, foreign key (references teams), indexed|
|member_id|integer|not null, foreign key (references users), indexed|