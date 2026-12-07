```dataview
TABLE gym, estudio, lectura, meditacion
FROM "Diario"
SORT file.name DESC
LIMIT 14
```


```dataview
TABLE WITHOUT ID
  length(filter(rows, (r) => r.gym)) AS "Gym",
  length(filter(rows, (r) => r.estudio)) AS "Estudio",
  length(filter(rows, (r) => r.lectura)) AS "Lectura",
  length(filter(rows, (r) => r.meditacion)) AS "Meditación"
FROM "Diario"
WHERE fecha >= date(today) - dur(7 days)
GROUP BY true
```


