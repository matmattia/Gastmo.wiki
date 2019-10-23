Query da eseguire per l'aggiornamento del database di Gastmo alla versione 1.0.7.

```sql
ALTER TABLE `products` CHANGE `vat` `vat` DECIMAL(4,2) NOT NULL;
ALTER TABLE `carts` CHANGE `qty` `qty` DECIMAL(5,3) NOT NULL DEFAULT '0';
```