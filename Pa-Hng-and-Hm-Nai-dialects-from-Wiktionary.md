# Pa-Hng and Hm Nai dialects from Wiktionary

**[Cliquez ici pour accéder à cette ressource](https://github.com/alxdrdelaporte/CRLAO/tree/master/Pa-Hng%20and%20Hm%20Nai%20dialects%20from%20Wiktionary)**

## Résumé

Ce répertoire contient une extraction du premier tableau présent sur la page [Appendix:Pa-Hng comparative vocabulary list](https://en.wiktionary.org/wiki/Appendix:Pa-Hng_comparative_vocabulary_list) de [Wiktionary](https://en.wiktionary.org).

Il est disponible tel que présenté sur la page d'origine (fichier `Pa-Hng_and_Hm_Nai_dialects_FullTable.tsv`) mais également restructuré de 2 façons :
* Une ligne de données = un mot dans toutes les variantes où il est disponibles, avec les langues comme étiquettes de colonnes (fichier `Pa-Hng_and_Hm_Nai_dialects.tsv`).
* Idem, avec en plus les numéros de page lorsqu'ils sont disponibles (fichier `Pa-Hng_and_Hm_Nai_dialects_pageNum.tsv`).

Sont également mis à disposition les 3 scripts Python (fichiers portant l'extension `.py`) permettant de générer ces 3 tableaux de données.

## Format des fichiers

### Scripts Python

**Si vous ne souhaitez pas créer de nouveaux fichiers mais simplement récupérer les tableaux de données, vous n'avez pas besoin de ces fichiers.**

Si vous souhaitez éxécuter les scripts Python (fichiers `.py`), [Python 3](https://www.python.org/downloads/) doit être installé sur votre machine. Vous êtes tout à fait libre de modifier ces scripts pour les adapter à vos besoins.

### Tableaux de données

Les 3 tableaux sont disponibles au format `.tsv`. Il s'agit d'un format `.csv` dont les cellules sont séparées par une tabulation.

Vous pouvez :
* Consulter le tableau en ligne, simplement en cliquant sur le nom du fichier. Vous pourrez alors effectuer une recherche basique dans le tableau grâce au champ _Search this file..._ présent en haut du tableau.
* Télécharger le fichier pour le sauvegarder dans votre ordinateur, par exemple en faisant un clic droit sur le nom du fichier puis _Enregistrer la cible du lien sous..._. Vous pourrez ensuite ouvrir ce fichier dans un tableur, tel qu'Excel ou LibreOffice Calc.

## Pour en savoir plus

La construction et le fonctionnement du script `extract_table_from_webpage.py` sont détaillées dans [un article du carnet Hypotheses _Tekipaki_](https://tekipaki.hypotheses.org/14). Ce script permet d'extraire un tableau d'une page web pour en faire un fichier `.csv`.

## À propos des données

Les données utilisées proviennent d'une page Wiktionary, dont le texte est sous licence [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Les travaux dérivés doivent être distribués sous les mêmes termes.

Les informations relatives à la licence [sont consultables ici](https://github.com/alxdrdelaporte/CRLAO/blob/master/Pa-Hng%20and%20Hm%20Nai%20dialects%20from%20Wiktionary/Wiktionary_license.md).