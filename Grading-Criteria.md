
# Grading Criteria Programmieren T3INF1004
In jedem Unterbereich werden die Punkte (gerne auch Links ins GIT) erklärt, wie das LO erreicht worden ist.
Alle Kriterien betreffen nur die Projektarbeit. Beweismaterial kommt aus dem Gruppenprojekt.

## FACHKOMPETENZ (40 Punkte)
- Die Studierenden kennen die Grundelemente der prozeduralen Programmierung. (10)
<!-- Siehe Kenntnisse in prozeduraler Programmierung: zutreffendes wählen und beweisen-->
- Datentypen -> Wir haben unterschiedliche Datentypen verwendet und umgewandelt (z.B. Zahl zu String, Float zu Int)
- E/A-Operationen: Wir haben über keydown-Erkennung den User-Input angebunden und verarbeiten diesen, um das Spiel zu steuern.
- Kontrollstrukturen -> Wir haben sowohl mit if-clauses als auch loops gearbeitet, um den Spiellauf zu steuern, Werte zu verarbeiten und bspw. zu checken, ob ein Zug möglich ist.
- Funktionen -> Wir haben sowohl mit Funktionen, als auch mit Klassen (Board.py & App.py) gearbeitet.
- Stringverarbeitung -> Wir haben Strings genutzt, um bspw. Texte auf dem Bildschirm darzustellen aber auch code-intern, z.B. um die Richtung, in die sich die Felder bewegen sollen von Funktion zu Funktion durchzugeben.
- Strukturierte Datentypen -> Wir haben das Grid-System als nested array implementiert.

- Sie können die Syntax und Semantik von Python (10)
<!-- Eine Stelle aus ihrem Programmieren wählen auf die sie besonders stolz sind und begründen -->
moveTiles Funktion in [Board.py](https://github.com/leoboehm/2048/blob/main/Board.py), Z. 107-226
```
def moveLeft(self):
        # remember merged positions to prevent multiple merges in one move
        mergedPositions = [[False for _ in range(4)] for _ in range(4)]
        
        for row in range(4):
            for col in range(4):
                moveRange = 0
                # check how many rows the tile can move to the left
                for colA in range(col):
                    if self.grid[row][colA] == 0:
                        moveRange += 1
                # move tile to the left
                if moveRange > 0:
                    self.grid[row][col - moveRange] = self.grid[row][col]
                    self.grid[row][col] = 0
                # check whether the tile and it's neighbour have the same value and have not already merged
                if self.grid[row][col - moveRange] == self.grid[row][col - moveRange - 1] \
                    and not mergedPositions[row][col - moveRange - 1] \
                        and not mergedPositions[row][col - moveRange]:
                    # merge tiles
                    self.grid[row][col - moveRange - 1] *= 2
                    self.grid[row][col - moveRange] = 0
                    mergedPositions[row][col - moveRange - 1] = True
                    # update score
                    self.score += self.grid[row][col - moveRange - 1]
```
Auf diese Funktion sind wir besonders stolz, da es viel Verständnis sowohl für die Syntax und Semantik von Python als auch für die logischen Abläufe hinter dem Code gebraucht hat. Wir mussten also nicht nur die Struktur von if-clauses und nested loops verstehen und anwenden, sondern auch verstehen, wie wir es schaffen können, die Zahlenfelder auf dem Spielfeld zu "bewegen", Zusammenstöße zu erkennen und die Werte dementsprechend anzupassen.

- Sie können ein größeres Programm selbständig entwerfen, programmieren und auf Funktionsfähigkeit testen (Das Projekt im Team) (10)
<!-- Anhand von commits zeigen, wie jeder im Projekt einen Beitrag geleistet hat -->
Wir haben anhand von GitHub-Issues Aufgabenpakete erstellt und aufgeteilt, in gemeinsamen Coding-Sessions umfangreichere Probleme gelöst und abwechselnd den Code der jeweils anderen getestet und ggf. überarbeitet.
![image](https://github.com/leoboehm/2048/assets/152961746/f48b11ae-e941-4915-b065-e05d9158d5c1)

- Sie kennen verschiedene Datenstrukturen und können diese exemplarisch anwenden. (10)
<!-- Eine Stelle aus dem Projekt wählen auf die sie besonders stolz sind und begründen -->
Besonders stolz sind wir auf das Grid-System, in dem die Zahlenwerte der einzelnen Felder gespeichert werden. Dieses haben wir als nested Array implementiert, um so die Zeilen und Spalten des Spielfeldes zu mimiken und konnten dann über (nested) loops die einzelnen Werte an der entsprechenden Stelle im Grid ansprechen.
```
self.grid = [[0,0,0,0],[0,0,0,0],[0,0,0,0],[0,0,0,0]]
```

## METHODENKOMPETENZ (10 Punkte)
- Die Studierenden können eine Entwicklungsumgebung verwenden um Programme zu erstellen (10)
<!-- Beweise anbringen für Nutzen folgender Tools (können links, screenshots und screnncasts sein) -->
<!-- zB -->
<!-- GIT -->
<!-- VSC -->
<!-- Copilot -->
<!-- other -->
Wir haben Visual Studio Code als Entwicklungsumgebung, sowie GitHub genutzt. Hier haben wir besonders mit [Issues](https://github.com/leoboehm/2048/issues) gearbeitet, um unser Projekt zu organisieren.

## PERSONALE UND SOZIALE KOMPETENZ (20 Punkte)
- Die Studierenden können ihre Software erläutern und begründen. (5)
<!-- Jeder in der Gruppe: You have helped someone else and taught something to a fellow student (get a support message from one person) -->

- Sie können existierenden Code analysieren und beurteilen. (5)
<!-- Pro Gruppe:You have critiqued another group project. Link to your critique here (another wiki page on your git) and link the project in the critique, use these evaluation criteria to critique the other project. Make sure they get a top grade after making the suggested changes -->
Wir haben [hier](https://github.com/leoboehm/2048/wiki/Grading-Criteria-eines-anderen-Projekts-(Snake)) das Projekt [Snake](https://github.com/TheGhodra/Projekt_Snake) bewertet.

- Sie können sich selbstständig in Entwicklungsumgebungen und Technologien einarbeiten und diese zur Programmierung und Fehlerbehebung einsetzen. (10)
<!-- Which technology did you learn outside of the teacher given input -->
<!-- Did you or your group get help from someone in the classroom (get a support message here from the person who helped you) -->
Wir haben hauptsächlich mit pygame gearbeitet. Die Funktionen haben wir zum Teil selbst gelernt, zum Teil uns gegenseitig beigebracht.

## ÜBERGREIFENDE HANDLUNGSKOMPETENZ (30 Punkte)
- Die Studierenden können eigenständig Problemstellungen der Praxis analysieren und zu deren Lösung Programme entwerfen (30)
<!-- Which parts of your project are you proud of and why (describe, analyse, link) -->
<!-- Where were the problems with your implementation, timeline, functionality, team management (describe, analyse, reflect from past to future, link if relevant) -->
Problematisch war für uns anfangs vor allem die Lücke zwischen unseren unterschiedlichen Kenntnisständen zu schließen. Mit viel Kommunikation, Organisationsarbeit, selbständigen Lernsessions, sowie gemeinsamen "Erklär-Stunden", haben wir es dann doch recht schnell geschafft, dieses Problem zu übergehen. Vor allem die Verteilung der Aufgaben haben wir eher nach dem Prinzip "Jede macht das was sie kann" anstatt "Jede macht das selbe" orientiert. Die Implementation hat konkret keine gravierenden Probleme aufgeworfen, an der einen oder anderen Stelle hat es allerdings etwas mehr Recherche und Nachdenken gebraucht (z.B. ein Display auf einem anderen darstellen, Zahlenfelder mergen).

## Kenntnisse in prozeduraler Programmierung:
- Algorithmenbeschreibung
- Datentypen
- E/A-Operationen und Dateiverarbeitung
- Operatoren
- Kontrollstrukturen
- Funktionen
- Stringverarbeitung
- Strukturierte Datentypen