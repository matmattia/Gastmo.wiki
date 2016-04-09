Query da eseguire per l'aggiornamento del database di Gastmo alla versione 1.0.5.

```sql
CREATE TABLE IF NOT EXISTS `products_votes` (
	`order` int(11) NOT NULL,
	`product` int(11) NOT NULL,
	`waste` float NOT NULL DEFAULT 0,
	`vote` TINYINT NULL,
	`vote_descr` TEXT NULL,
	PRIMARY KEY (`order`, `product`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;

ALTER TABLE `carts` ADD `waste` FLOAT NULL AFTER `actual_qty`;
```