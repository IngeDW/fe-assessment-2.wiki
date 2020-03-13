## Some code

git stash
git stash apply
git checkout -> wil je iets resetten?


## Git(hub) flow 

In master branch geen bugs, dit is namelijk de publiekelijke versie die de klant gaat zien.(git init)
Naast master branch bestaat de develop branch (git checkout —b develop (?)

Vanaf de develop branch(!) start je een feature f1 (f2 etc.) branch voor je eigen feature.
Maak zo veel features als je wilt vanaf de develop branch.
Commit je changes naar de develop branch (wanneer je t getest hebt).

Merge je feature in de develop branch
Delete daarna je feature branch

Let op.. de develop branch is nu geupdate met 1 van de features!
Develop branch merge je met je eigen feature.

Testen? Start een nieuwe **release** branch 1.0
Bug fixes merge je weer terug in de develop branch maar ook in je eigen feature branch

Alle fouten eruit? Merge het in de master branch!
Release branch kan verwijderd worden

Wel nog fouten in de master branch? -> maak een hotfix branch aan (vanaf master) als het kleine dingetje zijn.
