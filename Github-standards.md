# Github standards

Om een beter beeld te krijgen van onze voortgang en backups, gebruiken wij Github. 
Deze standards zijn opgesteld om de kwaliteit, leesbaarheid en maintenance van onze code makkelijker te maken. Door deze standaarden te volgen, kunnen we efficiënter samenwerken en ervoor zorgen dat onze Github leesbaar en toegankelijk is voor zowel huidige als toekomstige developers.

## Setup

Zorg dat je een gitignore bestand hebt, zodat je de Github pagina niet overstroomt met node-modules.
Voor veiligheid, privacy en gevoeligheid, is het ook van belang dat je zorgt dat de gitignore ervoor zorgt dat je geen .env doorstuurt met inloggegevens, api keys en andere gevoelige informatie.

Let op dat je ook op de juiste branche je code pusht, en niet al een paar branches achter loopt met je code, dit kan een irritante merge conflict veroorzaken als je later weer van branche wilt wisselen.


## Berichten

Wanneer er code wordt ge-commit, hebben de commit messages een duidelijke structuur.

- changed: bericht
- added: bericht
- removed: bericht

voorbeeld: 

```bash
    git commit -m "changed: tags in index.html"
```

## Branches

Om overzicht te houden van het project en conflicterende code te vermijden, gebruiken wij branches.

Een nieuw branch maak je (in ons geval) altijd vanaf `development`.

om van een branch te switchen naar een andere:
```bash
    git checkout branchnaam
```

om een nieuwe branch te maken:
```bash
    git checkout -b "branchnaam"
```


de branches kan je bekijken in Github onder het tabje "branches"
![gif video van branches](images/branches.gif)

Branch namen moeten passend zijn. In ons geval gebruik je voornamelijk "feature" voor de naam van jouw feature. Bijvoorbeeld `feature-likedislike`.

visuele weergave:

![afbeelding branches visueel](images/branches-workflow.png)

(bron: https://codingsight.com/git-branching-naming-convention-best-practices/)

