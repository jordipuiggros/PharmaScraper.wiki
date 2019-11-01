Aquest repositori forma part de la Pràctica 1 de l'assignatura Tipologia i cicle de vida de les dades de la Universitat Oberta de Catalunya (UOC). Consisteix en un Scraper que permet descarregar totes les direccions i telèfons de les Farmàcies del estat sempre i quan es trobin en aquest lloc web: http://esfarmacia.es/

Els fitxers que podreu trobar en aquest repositori són els següents:

**README**: Fitxer on detallarem les llibreries emprades pel funcionament del Scraper.

**farmacias.py**: Es un fitxer phyton on hi hem creat la classe farmacia i totes les funcions que permeten obtenir les dades.

**main.py** : En aquest fitxer phyton s'executa la funció que crearà un objecte de la classe farmacia i executarà les diferens funcions amb les que compta la classe farmacia per tal de construïr el dataset amb totes les dades.

**farmaDataset.csv** : En aquest csv hi trobarem el dataset resultat d'executar el webscraper.

No farem descripció dels components del grup, ja que pel cas d'aquesta pràctica s'ha fet de manera individual.

PD: El dataset resultant, veureu que conté alguna provincia repetida (una vegada amb accent, l'altre sense) entre d'altres dades que s'han de netejar. La neteja de dades és un pròposit que es treballarà en la següent pràctica d'aquesta assignatura, motiu pel qual deixarem el dataset d'aquesta manera.