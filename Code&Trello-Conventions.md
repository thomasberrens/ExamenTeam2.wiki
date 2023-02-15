### User story conventions:
- Iedere user story word aangegeven als “As a player, …”, “As a developer, …”
- Iedere user story heeft een criteria van wat de user story moet bevatten (je mag dit ook zien als subtasks)
- Een user story heeft een label die de prioriteit aangeeft.
- Als een user story “geblocked” wordt door een andere user story / subtask word dat in de beschrijving aangegeven als “BLOCKED BY: {user story}”
- Iedere user story heeft een “Author” nodig in de beschrijving (degene die de userstory heeft aangemaakt of zal oppakken)

### Git conventions:
- Een branch wordt aangegeven als “feature/userStoryName{-extension}”. {-extension} is optioneel en de {, } moet worden weggehaald.
- Als er aan een user story gewerkt gaat worden wordt er een branch voor aangemaakt.
- Branches worden gemerged met de main branch als het voldoet aan de “Definition of Done”
- Iedere branch wordt gechecked dmv een pull request voordat het naar de main branch gaat, de pull request wordt altijd gedaan door een andere developer.

### Code conventions:
- Class namen zijn PascalCase.
- “public” variabels geven we aan in PascalCase en worden aangestuurd door een C# property (get/set)
- “private” variabels beginnen met een _ en zijn camelCase.
- Variabels zijn altijd private tenzij een andere class de variabel moet kunnen gebruiken, in dat geval moeten er properties voor de variabel gemaakt worden.
- Functie parameters/argumenten/variabels worden aangegeven met camelCase.
- Functie namen zijn PascalCase.
- Een functie is alleen “public” als een andere class de functie moet kunnen gebruiken.
- Vermijd “ambiguous” class namen zoals  “Data”, “Impl”, “I” (word wel is gebruikt om een interface aan te geven). Streef naar namen die concreet kunnen aangeven waar de class voor functioneert.

