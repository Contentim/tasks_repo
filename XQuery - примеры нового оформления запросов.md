---
tags:
  - websoft
  - важное
---
```js
// представление ID
XQuery(`for $x in repositoriums where $x/parent_object_id =  ${XQueryLiteral(elem.id, TypeInteger)} return $x/id`)
```