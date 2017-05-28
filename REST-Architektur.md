
## Anmeldung

|Ressource|Methode|Semantik          |Content-Type(res)|Content-Type(req)|
|:-------|:--------|:------------------|:-----------------|:-----------------|
|/   |GET    |Anzeige eines Login/Register Feldes                  | | |
|/login |GET | Erzeugen des Login Feldes | | |
|/register|GET | Erzeugen des Register Feldes | | |
|/login |PUT  | Absenden des Login Formulares | | |
|/register |POST | Absenden des Register Formulares; erstellen eines neuen Accounts | | 

## Anwendung

|Ressource|Methode|Semantik          |Content-Type(res)|Content-Type(req)|
|:-------|:--------|:------------------|:-----------------|:-----------------|
|/Event |GET| Zeige bestehende Events an| | |
|/Event |PUT| Erstelle neues Event | | |
|/Event |POST | Aktualisiere Event | | |
|/Event |DELETE| Lösche Event, wenn selbst erstellt | | |
|/Bewertung | GET | Zeige Bewertung von aktuellem Event | | |
|/Bewertung | PUT | Erstelle neue Echtzeit Bewertung | | |
|/Bewertung | POST| Aktualiesere Bewertung, solange Event andauert | | | 
|/Bewertung | DELETE | Lösche Bewertung, wenn selbst erstellt
|/profile | GET | Zeige Profil eines Users | | | 
|/profile/edit | GET | Zeige die Funktion das Profil zu bearbeiten | | |
|/profile/edit | POST | aktualisere das eigene Profil | | |
|/Search |GET | Suche nach spezifischem Event | | |

                 
