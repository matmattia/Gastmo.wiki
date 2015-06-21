Query da eseguire per l'aggiornamento del database di Gastmo alla versione 1.0.3.

```sql
ALTER TABLE `carts` ADD `actual_qty` DECIMAL(5,3) NULL, ADD `vote` TINYINT NULL, ADD `vote_descr` TEXT NULL;

ALTER TABLE `orders` CHANGE `delivering` `status` TINYINT(1) NOT NULL DEFAULT '0';
```