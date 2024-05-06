# WorkHourCapture-Projekt

Wilkommen zum WorkHourCapture Wiki!

## Verweise

WorkHourCapture-Projekt auf [GitHub](https://github.com/CarstenKremser/workhourcapture)

Projektstatus auf [GitHub](https://github.com/users/CarstenKremser/projects/1)

## Motivation:

WorkHourCapture ist das CapstoneProjekt für das neuefische Fullstack Java Development BootCamp.

Die Idee zu diesem Projekt ist aus der Erfassung meiner Arbeitszeiten zur eigenen Kontrolle in einem Tabellenkalkulationsdokument entstanden, was zwar auf meine persönlichen Bedürfnisse eingerichtet war, aber nicht als sonderlich flexibel bei Sonderfällen erwies.


## Ziele und Umsetzung:

### Grundfunktionalität:

WorkHourCapture soll dazu dienen, Arbeitszeiten zu erfassen und für sich selbst auszuwerten. Dies soll möglichst effizient gestaltet sein, so dass die Erfassung der Zeit einfach und schell erfolgen kann.
Es sollen immer die Statusänderungen erfasst und in einer Datenbank gespeichert werden. Diese Statusänderungen werden durch eine Auswertungskomponente ausgelesen und ausgegeben. Dazu sollte der Auswertungszeitraum angegeben werden können.

_Erfassungsseite_

![ScribbleStartseite](https://github.com/CarstenKremser/workhourcapture/assets/162295056/ef003d00-fd30-445f-aa46-99e7af08889d)

Da alle Statusänderungen erfasst werden, sollte auch immer nachvollziehbar sein, wer wann was eingetragen hat. Falsche Buchungen sollten nicht einfach gelöscht oder geändert werden, sondern es sollte eine Korrekturbuchung erfolgen, die die originale Buchung invalidiert. Die Auswertung muss auch mit versehentlich nicht getätigten Buchungen umgehen können (z.B. durch das Einfügen von Dummy-Buchungen o.ä.).

_Auswertungsseite_

![ScribbleAuswertung](https://github.com/CarstenKremser/workhourcapture/assets/162295056/cb221d51-e27e-496e-9bc3-d28e0f996415)

Die Zeiterfassung sollte von mehreren Benutzern genutzt werden, d.h. es ist eine Nutzerverwaltung notwendig.

Diese Grundfunktionalität sollte die Webapplikation auf jeden Fall erfüllen.

### Optional angedachte Funktionserweiterungen:

Folgende Funktionserweiterungen wären auch sinnvoll:

* Hinterlegung eines Soll-Arbeitszeitenkalenders, um evtl. anfallende Mehr- oder Minderarbeitszeiten zu ermitteln. Dieser könnte auch mit einem Feiertagskalender (der ggf. einen Webdienst abfragt) sowie einem individuellen Abwesenheitskalender gekoppelt werden.

* Eine Erfassung nicht nur der generellen Arbeitszeiten, sondern auch von Zeiten für eine Aufgabe (mit Kurzbeschreibung der Aufgabe).


## Benutzte Technologien:

* Datenhaltung: MongoDB, ggf. relationales DBMS z.B. PostgreSQL
* Backend: Java mit SpringBoot/Spring Framework
* Frontend: HTML/CSS/TypeScript mit React

### optional:
* Benutzerauthentifizierung mit OAuth2 (anfangs mit GitHub, Google und ggf. Facebook wären wünschenswert)
* REST-Client für den Abruf von Feiertagen

