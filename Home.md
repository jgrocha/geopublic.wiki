### Upgrade to version 3.x

```sql
ALTER TABLE ppgis.plano
  ADD COLUMN background character varying(255);
```

```sql
ALTER TABLE ppgis.plano
  ADD COLUMN logo character varying(255);
```

```sql
ALTER TABLE ppgis.plano
   ALTER COLUMN planocls SET DEFAULT 'center top';
```
