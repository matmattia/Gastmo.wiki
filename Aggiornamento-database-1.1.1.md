Query da eseguire per l'aggiornamento del database di Gastmo alla versione 1.1.1.

```sql
CREATE TABLE `orders_totals` (
	`order` INT NOT NULL,
	`user` INT NOT NULL,
	`total` DOUBLE NOT NULL DEFAULT 0
);
ALTER TABLE `orders_totals` ADD PRIMARY KEY (`order`, `user`);
ALTER TABLE `orders` ADD `shipping_cost` DOUBLE NOT NULL DEFAULT '0' AFTER `user_group`;
```