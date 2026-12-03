---
tags:
  - websoft
  - важное
---
```sql
// представление ID
`for $elem in repositoriums where $elem/parent_object_id =  ${XQueryLiteral(<ID элемента>, TypeInteger)} return $elem/id`
```