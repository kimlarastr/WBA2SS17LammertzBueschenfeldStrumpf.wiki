# 1. Fall

## Beschreibung: 
Benutzer will ein stattfindendes Event finden.

## Exit-Kriterium: 
Die Datenbank wird für diesen Tag an diesem Ort überprüft und alle Events die das Ort und dem Kriterium entsprechen werden ausgegeben. 

## Fail-Kriterum: 
Es ist kein Event für diesen Tag vorhanden.

## Fallback: 
Der Benutzer bekommt die Option ein Event einzutragen oder nach einem anderen Tag oder einem anderen Ort zu 
             suchen. 


# 2. Fall

## Beschreibung: 
Am Tag des Events werden alle relevanten Information angezeigt

## Exit-Kriterium: 
Jeder erhält alle wichtigen Informationen zu dem Event.

## Fail-Kriterium: 
Es wurden nicht alle wichtigen Informationen eingetragen, oder falsche Informationen wurden eingetragen.

## Fallback: 
Zeigt man Interesse an diesem Event erhält man eine push Nachricht sobald ein anderer Nutzer weitere 
             Informationen eingetragen wurden.



# 3. Fall
##Beschreibung
User will live Bewertete Veranstaltungen finden
## Fail Kriterium: 
Keine live Bewertungen 
## Fallback: 
Bisherige Bewertungen der Veranstaltung anzeigen – Nutzer aktivieren den Dienst zu nutzen durch evtl.  Vergütungen

(
## Fail-Kriterium: 
Location kann nicht geortet werden
## Fallback: 
Ort kann manuell eingegeben werden
## Fail Kriterium: 
Keine Veranstaltungen in der Umgebung
## Fallback: 
User bitten Veranstaltungen einzutragen 
alternative Veranstaltungen in anderen Orten anzeigen 
Verbinden mit Facebook Veranstaltungen
)