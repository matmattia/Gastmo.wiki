Query da eseguire per l'aggiornamento del database di Gastmo alla versione 1.0.1.

```sql
UPDATE `pages` SET `page` = 'home' WHERE `url` = '/';

CREATE TABLE IF NOT EXISTS `contents` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `title` varchar(255) NOT NULL,
  `text` text NOT NULL,
  `slug` varchar(30) NOT NULL,
  `menu` int(11) NOT NULL DEFAULT '0',
  `menu_order` int(11) NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`)
) ENGINE=MyISAM  DEFAULT CHARSET=utf8;

INSERT INTO `contents` (`id`, `title`, `text`, `slug`, `menu`, `menu_order`) VALUES
(1, 'Home', '<p>Contenuto dell&rsquo;home page.</p>', 'home', 1, 0);
```