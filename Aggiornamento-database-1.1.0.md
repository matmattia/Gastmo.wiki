Query da eseguire per l'aggiornamento del database di Gastmo alla versione 1.1.0.

```sql
ALTER TABLE `carts` CHANGE `qty` `qty` DECIMAL(6,3) NOT NULL DEFAULT '0';
ALTER TABLE `carts` CHANGE `actual_qty` `actual_qty` DECIMAL(6,3) NOT NULL DEFAULT '0';
```