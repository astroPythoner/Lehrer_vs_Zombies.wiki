# Andere Anpassungen des Spiels

## In Constants.py

In der Datei constants.py findest du einige Werte, die du verändern kannst. ! Achtung viele davon dürfen nicht verändert werden. Verändere zudem nicht die Namen der Variablen, sondern nur die Werte wie in der Liste beschrieben.

Werte die du verändern kannst sind:

* start_width, start_height: Bildschirmgröße beim starten des Spiels
* FPS: maximale Anzahl der Bilder pro Sekunden, kann wenn viel gerechnet wird dennoch auch unter diesem Wert liegen
* TIME_MAP_LEVEL: Wie lange man im Mapmodus auf Zeit auf der Karte überleben muss (in ms)
* TIME_BETWEEN_ZOMBIE_WAVES: Wie viel Zeit im Arena Modus auf Zeit zwischen den Zombiewellen vergeht (in ms)
* SCHWIERIGKEIT_ZOMBIE_KILLS: Prozentualer Anteil der Zombies, die je nach Schwierigkeit weniger sind
* SCHWIERIGKEIT_HEALTH_KILLS: Prozentualer Anteil der Health Packs, die je nach Schwierigkeit weniger sind
* Farben: WHITE, BLACH, RED und BLUE machen wenig sinn verändert zu werden, ansonsten dürfen die Farben beliebig verändert werden
* SMALL_MAP_SICHTWEITE_FAKTOR: Wie viel mehr auf der Minikarte gesehen werden kann
* SMALL_MAP_ZOMBIE_COLOR: Farbe der Zombies auf der Minikarte
* SMALL_MAP_PLAYER_COLOR: Farbe des Spielers auf der Minikarte
* SMALL_MAP_ENDGEGNER_COLOR = Farbe des Endgegners auf der Minikarte
* game_music_volume: Lautstärke der Hintergrundmusik
* game_sound_volume: Lautstärke sonstiger Töne
* MAP_NAMES: Name der Karten (um zu lernen wie du neue Karten erstellen kannst lese dir [das Wiki dazu](https://github.com/astroPythoner/Lehrer_vs_Zombies/wiki/Wie-erstelle-ich-eine-neue-Karte) durch)
* MOB_SPEEDS: Beim erstellen des Zombies wird zufällig eine der Geschwindigkeiten gewählt
* MOB_HIT_RECT: In einem wie großem Rechteck die Zombie gegen etwas stoßen 
* MOB_HEALTH: Leben der Zombies
* MOB_DAMAGE: Wie viel Schaden ein Zombie macht. Wird beim erstellen des Zombies zufällig ausgewählt
* MOB_KNOCKBACK: Wie viel ein Spieler nach hinten geschubst wird, wenn er gegen ein Zombie knallt
* AVOID_RADIUS: Große des Kreises, den Zombies zwischen sich Platz lassen
* DETECT_RADIUS: Ab welcher Entfernung ein Zombie auf den Spieler läuft
* ENDGEGNER_HEALTH: Anzahl der Treffer je nach Schwierigkeit die gebraucht werden um Endgegner zu töten
* MAXIMAL_NUM_ENDGEGNER_ZOMBIES: Der Endgegner lässt immer wieder Zombies frei, damit der Endgegner nicht endlos Zombies erstellt und diese irgendwann zu viele werden gibt es eine Grenze, die je nach Level unterschiedlich ist
* MAXIMAL_NUM_EXTRA_ZOMBIES: Wie viele Zombies maximal auf dem Rest der Karte spannen sollen
* ENDGEGNER_MODUS_WECHSEL_TIME: Zeit zum wechseln der Modi
* ENDGEGNER_MOUDS_TIMES: Dauer der einzelnen Modi
* ENDGEGNER_MODUS_REIHENFOLGE: In welcher Reihenfolge die Modi durchgeführt werden, am Ende fängt es wieder von vorne an
* ENDGEGNER_SHOOT_RATE: Wie schnell der Endgegner schießt (WEAPON-Modus)
* ENDGEGNER_WEAPON_BARREL_OFFSET: Von wo aus der Schuß fliegt (WEAPON-Modus)
* ENDGEGNER_WEAPON_DAMAGE: Waffenschaden je nach Schwierigkeit (WEAPON-Modus)
* ENDGEGNER_WEAPON_BULLET_SPEED: Schussgeschwindigkeit (WEAPON-Modus)
* ENDGEGNER_NUM_ZOMBIES: Wie viele Zombies losgeschickt werden (ZOMBIE-Modus)
* ENDGEGNER_JUMP_TIME: Nach wie langer Zeit der Endgegner zum nächsten Punkt springt (WALK_N_JUMP-Modus)
* ENDGEGNER_WALK_SPEED: Laufgeschwindigkeit des Endgegners (WALK_N_JUMP-Modus)
* ENDGEGNER_WALK_WEAPON_RATE: Wie schnell beim laufen geschossen wird (WALK_N_JUMP-Modus)
* ENDGEGNER_WALK_SHOOT_OFFSET: Von wo aus der Schuß fliegt (WALK_N_JUMP-Modus)
* ENDGEGNER_TIME_NEW_POS_SEEN_BEFORE_JUMP: Wie lange an der nächsten Spawnstelle schon vorher ein Erdhaufen liegt (WALK_N_JUMP-Modus)
* HEALTH_PACK_RANGE: Anzahl der Pixel die sich ein Health-Pack hoch und runter bewegt
* HEALTH_PACK_SPEED: Geschwindigkeit mit der sich ein Health-Pack hoch und runter bewegt
* BG_MUSIC: Datei mit Hintergrundmusik
* PLAYER_HIT_SOUNDS: Datei mit Sound, die abgespielt werden, wenn der Spieler Schaden bekommt
* ZOMBIE_MOAN_SOUNDS: Datei mit Sound, die Zombies ab und zu machen
* ZOMBIE_HIT_SOUNDS: Datei mit Sound, wenn Zombies sterben
* AT_END_IMG: "Butter.png" ersetzen gegen Bild von dem, was am Ende gefunden werden soll
* TEXT_FIND_AT_END: Text mit Name des Objekt, das am Ende gefunden werden soll

Alle Variablen, die nicht in dieser Liste stehen sollten nicht verändert werden oder es macht keinen Unterschied sie zu verändern.

## Bilder
Beim verändern von Bilder solltest du die Größe der Bilder nicht verändern.

#### Endgegner
Du kannst die Bilder des Endgegners im Ordner img/Endgegner beliebig verändern, lasse die Name der Dateien jedoch gleich.

#### Zombies
Ähnlich wie für den Endgegner kannst du auch das Bild der Zombies verändern. Die Dateien im Ordner img/Zombie die verändert werden dürfen sind zombie.png, splat_red.png und splat_green.png

#### Hintergrundbild
Füge dein eigenes Hintergrundbild hinzu. Es muss im Ordner img liegen und background.png heißen. Die Größe des Bildes ist egal, es wird im Spiel so verzerrt, das es zur Fenstergröße passt

#### Andere
Auch andere Bilder wie die Livebar, das Herz oder die Erklärungen können verändert werden. Achte darauf, dass die Größe gleich bleibt


## Musik und Sounds

Zu Musik und Sounds findest du auch in constants.py Infos unter den Punkten BG_MUSIC, PLAYER_HIT_SOUNDS, ZOMBIE_MOAN_SOUNDS und ZOMBIE_HIT_SOUNDS. Du kannst eine andere Hintergrundmusik wählen und in constants.py zu BG_MUSIC einfügen. Du kannst auch andere Zombie und Player sounds hinzufügen und in constants.py anpassen.