```SQL
WITH 
type_convert AS ( 
SELECT 
    56 AS type_id 
  , 'int' AS type_name 
UNION 
SELECT 
    60 AS type_id 
  , 'money' AS type_name 
UNION 
SELECT 
    61 AS type_id 
  , 'datetime' AS type_name 
UNION 
SELECT 
    108 AS type_id 
  , 'numeric' AS type_name 
UNION 
SELECT 
    127 AS type_id 
  , 'bigint' AS type_name 
UNION 
SELECT 
    175 AS type_id 
  , 'char' AS type_name 
UNION 
SELECT 
    231 AS type_id 
  , 'nvarchar' AS type_name 
) 
SELECT 
    s.name AS schema_name 
  , t.name AS table_name 
  , c.name 
  , c.system_type_id 
  , tc.type_name 
  , c.max_length 
  , c.precision 
  , c.scale 
  , c.collation_name 
  , c.is_nullable 
  , c.is_identity 
FROM 
    sys.columns c 
INNER JOIN 
    sys.tables t 
ON 
    t.object_id = c.object_id 
INNER JOIN 
    sys.schemas s 
ON 
    s.schema_id = t.schema_id 
LEFT OUTER JOIN 
    type_convert tc 
ON 
    c.system_type_id = tc.type_id 
WHERE 
    t.name LIKE 'mst_%' 
AND s.name = 'dbo' 
;
```