```dataview
TABLE gym, estudio, lectura
FROM "Diario"
SORT file.name DESC
LIMIT 14
```

```dataview
TABLE WITHOUT ID length(rows) AS "Días de gym"
FROM "Diario"
WHERE gym = true AND fecha >= date(today) - dur(7 days)
GROUP BY true
```
