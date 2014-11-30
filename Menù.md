Il menù viene generato automaticamente estraendo tutti i contenuti che hanno il valore di "Posizione nel menu" maggiore di 0.
Alla fine di queste voci, se l'utente ha fatto il login, viene mostrata la voce del menù che porta alla pagina degli ordini. Sotto questa voce, viene generato automaticamente un sotto-menù utilizzando tutti i contenuti che hanno il valore di "Posizione nel menu degli ordini" maggiore di 0.
Sia "Posizione nel menu" che "Posizione nel menu degli ordini" vengono utilizzati per ordinare in maniera crescente le voci del menù.

Nel [file _functions_custom.php_](https://github.com/matmattia/Gastmo/wiki/Functions_custom.php) è possibile creare la funzione _getMoreMenu_ per aggiungere ulteriori voci al menù. Questa funzione accetta un solo parametro che identifica la posizione delle voci del menù e deve restituire un array con le voci da restituire e aggiungere al menù.
Le posizioni sono:
* "before_contents": inizio del menù prima dei contenuti;
* "after_contents": dopo i contenuti e prima della voce del menù che porta alla pagina degli ordini;
* "after_order": dopo la voce del menù che porta alla pagina degli ordini (viene mostrato anche se l'utente non ha fatto il login, quindi, se necessario, bisogna fare il controllo all'interno della funzione).
L'array da restituire deve essere formato dalle voci del menù che, a loro volta, sono degli array formati da: * "url": link a cui deve puntare la voce del menù;
* "title": testo della voce del menù;
* "children": eventuale array che contiene le voci per formare un sotto-menù.
In questo esempio viene inserito un link a Google dopo le voci dei contenuti e una serie di link utili relativi ai GAS dopo la voce che porta alla pagina degli ordini:
`	/**
	 * Restituisce le voci di menù aggiuntive
	 * @param string $pos posizione
	 * @return array
	 */
	function getMoreMenu($pos) {
		$menu = array();
		switch (is_string($pos) ? $pos : null) {
			case 'after_contents':
				$menu = array(
					array('url' => 'http://www.google.it/', 'title' => 'Google')
				);
			break;
			case 'after_order':
				$menu = array(
					array('url' => '#', 'title' => 'Link utili', 'children' => array(
						array('url' => 'http://www.retegas.org/', 'title' => 'Rete GAS'),
						array('url' => 'http://www.aequos.eu/', 'title' => 'Aequos')
					))
				);
			break;
		}
		return $menu;
	}`