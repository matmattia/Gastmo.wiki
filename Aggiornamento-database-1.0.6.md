Query da eseguire per l'aggiornamento del database di Gastmo alla versione 1.0.6.

```sql
-- --------------------------------------------------------

--
-- Struttura della tabella `gas`
--

CREATE TABLE IF NOT EXISTS `gas` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `title` varchar(100) NOT NULL,
  `parent` int(11) NULL,
  `type` char(1) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `parent` (`parent`),
  KEY `type` (`type`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Struttura della tabella `users_gas`
--

CREATE TABLE IF NOT EXISTS `users_gas` (
  `user` int(11) NOT NULL,
  `gas` int(11) NOT NULL,
  PRIMARY KEY (`user`,`gas`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```