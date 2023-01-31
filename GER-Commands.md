# Vorwort
Alle Befehle und Befehlszugehörigen Permissions sind änderbar! Alles was folgt sind die Standarteinstellungen!<br>
<b>Tipp: Falls für eine Permissiongruppe nur jeweils eine Permission vergeben werden soll, um alles etwas einfacher zu machen, kann man in commands.yml bei allen Befehlen diese einsetzten. So sparrt man sich Arbeit. Einfach die Yaml dann auf die anderen Server rüberziehen.</b>

# Bedeutung von Zeichen
Bei Befehlen werden immer Zeichen eingesetzt um Zustände zu beschreiben. Hier folgt deswegen eine Liste zum Verständnis.
* [] = Argument ist optional
* <> = Argument muss eingesetzt sein
* [<> <> []] = Argumentenreihe ist optional, jedoch falls genutzt sind Argument 1 und 2 pflicht, Argument 3 ist weiterhin optional
* <[] <>> [] [] = Argumentenreige ist Plicht, jedoch bei einer Angabe von 2 Argumenten, ist das 1 Argument nicht mehr optional.
* Seitenzahlen fangen immer bei 0 an.

# Befehle
|Benutzung|Beschreibung|
|---------|---------|
|/bup|InfoBefehl für alle Befehle des BUP Plugins, welche man selbst die Permission für hat.|
|/bottle|Zeigt an, wieviel Exp man momentan hat, wieviel Exp in und aus Flaschen kommen und somit wieviel Flaschen man füllen könnte.|
|/bottle calculate [level]|Kalkuliert wieviel Expflasche benutzt oder abgefüllt werden können bis zum einem gewissen Level.|
|/bottle fill [Zahl:Benutzung(Flasche oder Level etc.)]|Füllt die gesamte Spielerexp in Glasflaschen oder ein gewisse Flaschenanzahl. Optional bis zu einem gewissen Level.|
|/bottle use [Number:Useage(bottle or level etc.)]|Öffnet und benutzt alle oder die angegebene Anzahl an Erfahrungsflaschen um deren Exp aufzunehmen. Optional bis zu einem gewissen Level.|