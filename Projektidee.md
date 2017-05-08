## Szenario

Alina geht am Wochenende gerne aus und lernt neue Leute kennen. Doch herauszufinden wo in ihrer Stadt abends etwas los ist, ist schwieriger als gedacht. Alle ihre Freunde haben entweder keine Ahnung oder keine Lust sich auf den Weg zu machen, um den Ort zu erkunden. Was Alina fehlt ist eine Möglichkeit interaktiv mit anderen Menschen aus ihrem Ort zu kommunizieren und so schnell in Erfahrung zu bringen, wo man sich wann blicken lassen sollte, um etwas zu erleben. 

## Lösungsansatz

Es soll eine Applikation entwickelt werden, durch die man auf einen Blick alle Events der Stadt im Blick hat und so entscheiden kann, wohin man am Ende gehen möchte. Dabei kann es sich um Partys (in Bars, Clubs...) oder auch um Konzerte im Ort handeln. 
Dienstnutzer

## Das Projekt

In der Applikation haben angemeldete User die Möglichkeit Events selbst einzustellen, zu bewerten oder nach bestimmten Events zu suchen. Dabei stehen wird immer Beginn des Events, Ort, Dauer und Preis, sofern ein Preis für den Einlass gefordert wird. Auch werden die verschiedenen Events jeweils in Altersgruppen (ab 16, ab 18) unterteilt. Durch das Bewertungstool kann jeder User sehen, ob sich ein Besuch tatsächlich lohnt oder ob man lieber weiter suchen oder aber zu Hause bleiben sollte. Als nicht angemeldeter User hat man (nur) die Möglichkeit alle Events auf einen Blick zu haben.

### SRP Analyse 

Der Dienstgeber stellt die Plattform  
Der Dienstgeber stellt den Hauptspeicher (Langzeitspeicher)  
Der Dienstgeber stellt das Framework (Benutzeroberfläche)  
Der Dienstgeber kümmert sich um das Speichern der Events welches über den Dienstnehmer vom Client bezogen wird  
  

Der Dienstnehmer stellt die Verbindung (Dienstgeber zu Client)  
Der Dienstnehmer bezieht Daten von Dienstgeber  
Der Dienstnehmer bezieht Daten von Client  
Der Dienstnehmer macht den Abgleich der Daten (Client/Dienstgeber wegen Echtzeit Abgleich)  
Der Dienstnehmer stellt den Zwischenspeicher (Cache)  



Der Client bezieht Daten von Dienstgeber  
Der Client stellt Daten an Dienstnehmer  
Der Client stellt Daten an Dienstgeber  