Welkom bij de SosIT18 wiki!\ 
Hier schrijven we informatie welke handig kunnen zijn voor alle teamleden maar niet in code thuishoren.

Maak gerust nieuwe pagina's aan als je veel informatie hebt.

# Naamgeving branches
We hebben twee grote branches, _master_ en _develop_.\ 
Op _develop_ mergen we onze werkende branches. Hier is één review voor nodig op de pull request. Op _master_ mergen we als we een release uitbrengen. Een release moet voldoende getest zijn en heeft vier reviews nodig.

Nieuwe branches beginnen met de categorie. Dit zijn nu: 
* `feature/` voor het werken aan nieuwe features.
* `test/` voor het testen van code zonder dat gemerged moet worden met develop.
* `hotfix/` voor het maken van een kleine patch op de master of develop branch.

Na de categorie komt het nummer van de overeenkomende kaart in Trello gevolgd door een underscore.\ 
Hierna komt een titel van de branch in UpperCamelCase. Dit benoemt de feature die je gaat schrijven.\ 
Bijvoorbeeld: `feature/32_NavbarJavaKlasse`