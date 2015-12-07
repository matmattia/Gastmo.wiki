Query da eseguire per l'aggiornamento del database di Gastmo alla versione 1.0.3.

```sql
CREATE TABLE IF NOT EXISTS `carts_extras` (
  `order` int(11) NOT NULL,
  `user` int(11) NOT NULL,
  `extra` varchar(20) NOT NULL,
  `title` varchar(255) NOT NULL,
  `um` varchar(10) NOT NULL,
  `qty` float NOT NULL,
  `price` decimal(6,3) NOT NULL,
  PRIMARY KEY (`order`,`user`,`extra`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```