How We Discovered This API

We were looking for a way to get the Original MySQL SQL from WrenAI.
WrenAI internally generates a virtual SQL (called Wren SQL) which cannot
run directly on MySQL. We needed the real MySQL SQL.

We found this by searching the WrenAI source code:
bashfind /home/intileo/Desktop/wren-ai -name "*.ts" | \
  xargs grep -l "nativeSql\|wren-engine" 2>/dev/null

This returned a file:
/home/intileo/Desktop/wren-ai/WrenAI/wren-ui/src/pages/api/v1/generate_sql.ts

Inside this file we found a parameter called returnSqlDialect.
When set to true, the API returns the real MySQL SQL instead of Wren SQL.
We verified it works by running:

curl -s -X POST http://localhost:3001/api/v1/generate_sql \
  -H "Content-Type: application/json" \
  -d '{
    "question": "how many deals are there?",
    "returnSqlDialect": true
  }'
And it returned the real MySQL executable SQL. 

Source Code Reference
The API is defined in this file inside the WrenAI project:
wren-ui/src/pages/api/v1/generate_sql.ts
The request interface defined in source code:
typescriptinterface GenerateSqlRequest {
  question:          string;   // required — the English question
  threadId?:         string;   // optional — for follow-up questions
  language?:         string;   // optional — response language (default: EN)
  returnSqlDialect?: boolean;  // optional — true = get real MySQL SQL
}

The critical part of the source code that gets real MySQL SQL:
typescript// If returnSqlDialect is true, also get and return the native SQL
if (returnSqlDialect && sql) {
  nativeSql = await ibisAdaptor.getNativeSql({
    dataSource: project.type,   // MYSQL
    sql,                        // Wren SQL from LLM
    mdl: lastDeploy.manifest,   // complete database map (421,939 chars)
  });
  sql = nativeSql || sql;       // replace wren sql with real mysql sql
}

What You Send (API Request)
URL:     POST http://localhost:3001/api/v1/generate_sql
HEADER:  Content-Type: application/json
Request Body
json{
  "question":         "how many deals are there?",
  "returnSqlDialect": true
}
Request Fields Explained
FieldTypeRequiredDescriptionquestionstringYESEnglish question about your datareturnSqlDialectbooleanYESMust be true to get real MySQL SQLthreadIdstringNOPass previous threadId for follow-up questionslanguagestringNOLanguage for AI reasoning (default: EN)
Important

returnSqlDialect: true is REQUIRED
Without it you get Wren SQL which CANNOT run on MySQL
With it you get Original SQL which runs directly on MySQL


What You Receive (API Response)
json{
  "id":       "206c9993-ebe7-4b1b-98ae-0c1281cf8fe4",
  "sql":      "SELECT COUNT(1) AS `count(*)` FROM (SELECT __source.`dealId` AS `dealId`, __source.`title` AS `title`, __source.`status` AS `status`, __source.`expectedCloseDate` AS `expectedCloseDate` ... FROM crm_r_tech_solution_101.`Deals` AS __source) AS `crm_r_tech_solution_101_Deals`",
  "threadId": "d6c05a7c-d391-4cf9-aee9-c512773e4740"
}
Response Fields Explained
FieldDescriptionidUnique ID for this specific requestsqlReal MySQL executable SQL — run this on your databasethreadIdSave this for follow-up questions in the same conversation
The sql Field — What It Looks Like
The returned SQL wraps the query in a subquery. This is how WrenAI works internally.

Example for "how many deals are there?":

sqlSELECT COUNT(1) AS `count(*)`
FROM (
  SELECT
    __source.`dealId`            AS `dealId`,
    __source.`title`             AS `title`,
    __source.`status`            AS `status`,
    __source.`expectedCloseDate` AS `expectedCloseDate`,
    __source.`value`             AS `value`,
    -- ... all columns of the Deals table
  FROM crm_r_tech_solution_101.`Deals` AS __source
) AS `crm_r_tech_solution_101_Deals`
This SQL runs directly on MySQL. 
The subquery includes all columns because WrenAI maintains the full
virtual table structure, even for COUNT queries.

What Happens Internally (Step By Step)-
When you call POST /api/v1/generate_sql, the following happens
automatically inside WrenAI. You do not control or call any of these —
they all happen internally.

Internal Step 1 — Read Project Configuration
generate_sql reads from SQLite database:
  SELECT * FROM project LIMIT 1

Gets:
  project.id   = 6
  project.type = "MYSQL"

Also reads last deployment:
  SELECT * FROM deploy_log
  WHERE status = 'SUCCESS'
  ORDER BY id DESC LIMIT 1

Gets:
  deploy.hash     = "112352e84310fe94aa2ad9f1ef7d5505fa991795"
  deploy.manifest = { ...421,939 characters of JSON... }
                    (complete map of all 115 database tables)

If no deployment exists → returns error immediately:
  { "message": "No deployment found, please deploy a model first" }

Internal Step 2 — Submit Question To AI Service
generate_sql makes this HTTP call internally:

API CALL 1:
───────────────────────────────────────────────
URL:    POST http://localhost:5555/v1/asks
SENDS:
{
  "query": "how many deals are there?",
  "id":    "112352e84310fe94aa2ad9f1ef7d5505fa991795"
           ↑
           this is the MDL hash — tells wren-engine
           which database schema to use
}

RETURNS IMMEDIATELY:
{
  "query_id": "5b3a9f08-57e3-4f6e-9ff3-ad51043f8af4"
}
           ↑
           just a tracking ID
           answer is NOT ready yet
───────────────────────────────────────────────

Internal Step 3 — AI Service Processes The Question
This happens completely inside wren-ai-service (port 5555).
Nobody calls anything here — it runs automatically.
A) Takes the question:
   "how many deals are there?"

B) Converts question to embedding vector using embedding model:
   [0.234, -0.891, 0.445, 0.123, ...]
   (numbers that represent the meaning of the question)

C) Searches Qdrant vector database with that embedding:
   Finds top 10 most relevant tables from all 115 tables:
   - crm_r_tech_solution_101_Deals
   - crm_r_tech_solution_101_DealDetails
   - crm_r_tech_solution_101_DealProducts
   - ... 7 more related tables

D) Builds DDL (structure) of those 10 tables:
   CREATE TABLE crm_r_tech_solution_101_Deals (
     dealId INT,
     title VARCHAR,
     status VARCHAR,
     expectedCloseDate DATE,
     value DECIMAL,
     ...
   )

E) Sends to Mistral LLM (via OpenRouter) with prompt:
   "Given these 10 table structures:
    [DDL of 10 tables]
    Write SQL for: how many deals are there?"

F) Mistral LLM returns Wren SQL:
   SELECT COUNT(*) FROM crm_r_tech_solution_101_Deals

G) Status changes to "finished"
   Result is ready to be fetched

Internal Step 4 — Poll Until AI Finishes
generate_sql polls automatically every 1 second:

API CALL 2 (repeats until finished):
───────────────────────────────────────────────
URL: GET http://localhost:5555/v1/asks/5b3a9f08-57e3-4f6e-9ff3-ad51043f8af4

First response (still thinking):
{ "status": "processing" }

...waits 1 second, calls again...

Second response (still thinking):
{ "status": "processing" }

...waits 1 second, calls again...

Final response (DONE):
{
  "status": "finished",
  "response": [
    {
      "sql": "SELECT COUNT(*) FROM crm_r_tech_solution_101_Deals",
      "type": "llm"
    }
  ]
}
───────────────────────────────────────────────

NOTE: This SQL is WREN SQL.
"crm_r_tech_solution_101_Deals" is a VIRTUAL table name.
This does NOT exist in MySQL.
Running this directly on MySQL will give an error.
This is why we need Internal Step 5.

Internal Step 5 — Translate To Real MySQL SQL
Because returnSqlDialect = true
generate_sql calls ibis-server for translation:

API CALL 3:
───────────────────────────────────────────────
URL:    POST http://ibis-server:8000/v1/native-sql
        (internal Docker network — not accessible from outside)

SENDS:
{
  "sql":        "SELECT COUNT(*) FROM crm_r_tech_solution_101_Deals",
  "mdl":        { ...421,939 chars of manifest/MDL... },
  "dataSource": "MYSQL"
}

The MDL manifest tells ibis-server:
  Virtual name: "crm_r_tech_solution_101_Deals"
       ↓ is actually ↓
  Real MySQL table: crm_r_tech_solution_101.Deals
  Real columns: dealId, title, status, expectedCloseDate...

ibis-server translates and RETURNS real MySQL SQL:
  SELECT COUNT(1) AS `count(*)`
  FROM (
    SELECT
      __source.`dealId` AS `dealId`,
      __source.`title`  AS `title`,
      ... all columns ...
    FROM crm_r_tech_solution_101.`Deals` AS __source
  ) AS `crm_r_tech_solution_101_Deals`
───────────────────────────────────────────────

Internal Step 6 — Return To Caller
generate_sql returns the real MySQL SQL back to you:

{
  "id":       "206c9993-ebe7-4b1b-98ae-0c1281cf8fe4",
  "sql":      "SELECT COUNT(1)... FROM crm_r_tech_solution_101.Deals...",
  "threadId": "d6c05a7c-d391-4cf9-aee9-c512773e4740"
}

All Internal API Calls — Summary
YOU MAKE:     1 API call to generate_sql
              ↓
INTERNALLY:   3 API calls happen automatically

┌─────┬──────────────────────────────────────────────────────┐
│  #  │ API Call                                             │
├─────┼──────────────────────────────────────────────────────┤
│  1  │ POST http://localhost:5555/v1/asks                   │
│     │ Submits question to AI service                       │
│     │ Returns: query_id (UUID)                             │
├─────┼──────────────────────────────────────────────────────┤
│  2  │ GET http://localhost:5555/v1/asks/{query_id}         │
│     │ Polls every 1 second until AI finishes               │
│     │ Returns: Wren SQL (virtual table names)              │
├─────┼──────────────────────────────────────────────────────┤
│  3  │ POST http://ibis-server:8000/v1/native-sql           │
│     │ Translates Wren SQL to real MySQL SQL                │
│     │ Uses MDL manifest to map virtual → real tables       │
│     │ Returns: Original MySQL SQL                          │
└─────┴──────────────────────────────────────────────────────┘

Wren SQL vs Original SQL — The Difference
This is the most important concept to understand.
Wren SQL (what LLM generates — CANNOT run on MySQL)
sqlSELECT COUNT(*) FROM crm_r_tech_solution_101_Deals

Uses virtual table name crm_r_tech_solution_101_Deals
This table does NOT exist in MySQL
Running this directly gives: Table not found error

Original SQL (what ibis-server returns — RUNS on MySQL)
sqlSELECT COUNT(1) AS `count(*)`
FROM (
  SELECT
    __source.`dealId`            AS `dealId`,
    __source.`title`             AS `title`,
    __source.`status`            AS `status`,
    __source.`expectedCloseDate` AS `expectedCloseDate`,
    -- ... all columns
  FROM crm_r_tech_solution_101.`Deals` AS __source
) AS `crm_r_tech_solution_101_Deals`

Uses real MySQL database crm_r_tech_solution_101
Uses real table Deals
Runs directly on MySQL 
Returns correct result