## Terminal code

* git stash
* git stash apply
* git checkout -> wil je iets resetten?


# Git flow 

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

![githublow](https://user-images.githubusercontent.com/58260360/77067806-da5a4e00-69e5-11ea-9102-cb0e4d3fb1ce.png)

! **Voordelen**: dit gebruiken ze ook in professionele bedrijven, extra veiligheid

# Github flow 

Github uses full request (ook bij gitflow..)
Geen develop branch hier!
Start features vanaf de master branch.
Feature af? -> maak pull request aan, selecteer daar de feature branch to merch into master.
Laat code checken door een ander teamlid. Merg je pull request daarna to the master

![gitflow](https://user-images.githubusercontent.com/58260360/77067815-dcbca800-69e5-11ea-965b-b011a0827f34.jpg)

! **Voordeel**: simpeler dat gitflow, overzichtelijk met 1 branch