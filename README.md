# antiquitenumerique

Modèle de Fichier RDG README --- Général --- Version: 0.1 (2022-11-22) 

Ce fichier README a été généré le [2026-12-08] par [Marianne Ollivier].

Dernière mise-à-jour le : [2026-12-22].

# INFORMATIONS GENERALES

## Titre du jeu de données : Exemplier du corpus sur le mémoire de Marianne Ollivier, *Dynamique familiale et christianisme en Afrique du Nord, IIe - Ve siècle.*

## Description : 
 Corpus de sources en latin avec leurs traductions française, encodés en markdow et en XML-TEI. Corpus utilisé dans l'étude des dynamiques familiales en Afrique du Nord du IIe au Ve siècle.
## DOI: Non applicable
 
## Adresse de contact : marianne.ollivier@univ-lyon2.fr
 

# INFORMATIONS METHODOLOGIQUES

## Description des sources et méthodes utilisées pour collecter et générer les données :
 - Extraits relevés dans des éditions et traductions publiées, référencées dans l’élément `sourceDesc` de chaque fichier (éditeur scientifique, lieu, maison d’édition, date).
- Corpus réparti entre Tertullien, Cyprien de Carthage, Augustin d’Hippone et les Passions des martyrs africains.
- Extrait selectionné en fonction du vocabulaire utilisé, mis en avant dans les textes.
## Méthodes de traitement des données :
- Un dossier par auteur ou par genre, puis un dossier par œuvre.
- Encodage en XML-TEI : un `teiHeader` pour les métadonnées, une division (`div type="section"`) par extrait, un paragraphe latin (`xml:lang="la"`) et sa traduction (`xml:lang="fr"`).
- Encodage en Markdonw.
- `persName` balise les noms de personnes ; `emph` met en évidence des termes, notamment le vocabulaire de la famille (*puella*, *pater*, *frater*, *uxor*, *uirgo*…).
- Analyse du corpus (`data/introduction_au_corpus.md`) et bibliographie produites avec l’aide de Mistral Medium 3.5 (skills *deep-research* et *document-review*). Les prompts sont conservés dans `prompts/`.

## Procédures d’assurance-qualité appliquées sur les données :
compléter

## Autres informations contextuelles :
- Les fichiers en XML-TEI se lisent avec tout éditeur de texte ; un éditeur XML facilite la validation.

# APERCU DES DONNEES ET FICHIERS
## Convention de nommage des fichiers :
- Dossiers : nom de l’auteur ou du genre, puis titre de l’œuvre.
- Fichier de texte : `text.xml` (exception : `Marien.xml`).
- Journal : date au format `AAAA-MM-JJ.md`.

## Arborescence/plan de classement des fichiers :
```
antiquitenumerique/
├── README.md
├── data/
│   ├── introduction_au_corpus.md   analyse chronologique du corpus
│   ├── suivi.md                    (vide)
│   └── corpus_textes/
│       ├── Augustin d'Hippone/     (à compléter)
│       ├── Tertullien/             (à compléter)
│       ├── Cyprien de Carthage/    6 œuvres
│       └── Passions/               8 textes
├── journal/                        suivi daté du projet
└── prompts/                        prompts utilisés avec l’IA
```

# INFORMATIONS SPECIFIQUES AUX DONNEES POUR : [NOM DU FICHIER]

<Le cas échéant, reproduire cette section pour chaque dossier ou fichier.
Les éléments se répétant peuvent être expliqués dans une section initiale commune.>

<Pour les données tabulaires, fournir un dictionnaire des données/manuel de codage contenant les informations suivantes :>
## Liste des variables/entêtes de colonne :

Pour chaque nom de variable ou entête de colonne, indiquer :
 
    -- le nom complet de la variable sous forme “lisible par les humains” ; 
    -- la description de la variable ; 
    -- unité de mesure, si applicable ; 
    -- séparateur décimal *i.e.* virgule ou point, si applicable ; 
    -- valeurs autorisées : liste ou plage de valeurs, ou domaine ;
    -- format, si applicable, e.g. date>

## Code des valeurs manquantes : 
<Definir les codes ou symboles utilisés pour les valeurs manquantes.>

## Informations additionnelles : 
<Toute information que vous jugez utile pour mieux comprendre le fichier>
