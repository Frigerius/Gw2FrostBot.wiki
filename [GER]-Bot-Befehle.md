Vorabinformationen: Eckige Klammern [] symbolisieren einen Übergabeparameter. Diese können aus einem Wort, oder einem Satz bestehen. Willst du nur ein Wort übergeben, so kannst du dies z.B. wie folgt machen: !command Parameter. Willst du einen Satz als Parameter übergeben, musst du dies mit Anführungszeichen kennzeichnen: !command "Ein etwas längerer Parameter". Der Großteil der Parameter ist notwendig, optionale Parameter sind durch Klammern gekennzeichnet: !command [(optionaler Parameter)]. Bei mehr als einem Parameter ist die Reihenfolge bindend.

|Befehl|Verfügbarkeit|Beschreibung|
|------|--------------|--------------|
|!help [(Name eines Befehls)]|Jeder|Ohne Parameter wird eine Liste der Verfügbaren Befehle aufgelistet. Bei Übergabe eines Befehls (z.B. !help homepage) wird eine detailliertere Beschreibung des Befehls angezeigt.|
|!homepage|Jeder|Gibt folgenden Link aus: abaddons-maul.de/|
|Befehle für den Verifizierungsprozess|||
|!verify [(API-Key)]|Gäste/Unverifiziert|Ohne Parameter wird direkt eine Anfrage an die Verifizierer eingereicht. Wird ein gültiger API-Key übergeben (z.B. !verify XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXXXXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX), führt der Bot eine automatische Verifizierung durch.|
|!listverifier|Verifizierer/Community Team|Listet alle verfügbaren Verifizierer auf.|
|!helpverify|Verifizierer/Community Team|Antwort auf eine Verifizierungsanfrage durch den Bot. Zieht dich und die Betroffenen Nutzer in den Verifizierungs-Channel|
|!pauseverify|Verifizierer/Community Team|Entfernt dich aus der Liste der verfügbaren Verifizierer. Gilt nur bis zum neuen Verbinden mit dem Server und wird mit !resumeverify aufgehoben.|
|!resumeverify|Verifizierer/Community Team|Fügt dich wieder in die Liste der verfügbaren Verifizierer ein.|
|Befehle für Events||Ein Event ist ein temporäres Ereignis, welches von einem Kommandeur erstellt werden kann. So können z.B. Schulungen leichter beworben werden. Ein möglicher Anwendungsfall ist z.B. auch ein Kommandeur, welcher für die nächsten x Stunden leitet und dies durch ein solches Event im TS bewerben will. Aktuell stattfindende Events werden zusätzlich bei der Begrüßung von Nutzern hervorgehoben.|
|!listevents|Jeder|Listet alle stattfindenden Events auf.|
|!joinevent [Event-ID]|Ab Verifiziert|Bewegt dich in den Channel, in dem das Event mit der übergebenen ID stattfindet (z.B. !joinevent 42). Die ID des Events findest du über !listevents heraus.|
|!addevent [Titel] [Dauer in Stunden]|Ab Kommandeur|Fügt ein jetzt stattfindendes Event für deinen momentanen Channel zu. Gib ihm einen Titel und eine Dauer von 1-4h. Du kannst nur ein Event aktiv haben.|
|!delevent [ID]|Ab Kommandeur|Bricht dein Event mit der angegebenen ID ab.|
|Channel-Befehle||Befehle zur Erstellung oder Verwaltung von Event-Channels. Wird ein Channel vom Nutzer im Channel-Baum der Event-Channel erstellt, werden die Berechtigungen automatisch auf folgende Werte gestellt:
|||Betreten: 10|
|||Abonnieren: 7|
|||Beschreibung sehen: 10|
|||Ändern: 0|
|||Löschen: 60|
|!createchannel [Channel name]|Ab Kommandeur|Erstellt einen Channel im Channel-Baum der Event-Channel mit dem übergebenen Channel-Namen.|
|!setupchannel|Ab Kommandeur|Richtet deinen aktuellen Channel mit den Event-Channel spezifischen Berechtigungen.|
|!setrec|Ab Kommandeur|Setzt dem aktuellen Channel das Aufnahme-Symbol.|
|Gilden-Verwaltung||Befehle zur Verwaltung der Gilden-Server-Gruppen.|
|!listguilds|Ab Verifiziert|Listet alle Gilden auf, denen eine Server-Gruppe zugewiesen ist.|
|!joinguild [Gilden ID] [API-Key]|Ab Verifiziert|Tritt der Server-Gruppe der Gilde mit der angegebenen ID bei, sofern der API-Key bestätigt, dass du ein Mitglied bist.|
|!leaveguild|Mitglied einer GildenGruppe|Verlässt die Server-Gruppe deiner Gilde.|
|!listmember|Diplomat (Muss Gildenleiter sein)|Listet alle Member der Gilde auf, die in der Server-Gruppe sind.|
|!addmember [Name] [(IsLeader)]|Diplomat (Muss Gildenleiter sein)|Fügt den TS-User mit *Name* zur Gilde hinzu. Ist IsLeader = 1 wird er als Gildenleiter eingefügt.|
|!addmembers [Name1] [Name2]...|Diplomat (Muss Gildenleiter sein)|Fügt mehrere TS-User zur Gilde hinzu.|
|!addleader [Mitglied ID]|Diplomat (Muss Gildenleiter sein)|Ernennt das Mitglied mit der angegebenen ID zum Gildenleiter deiner Server-Gruppe.|
|!kickmember [Mitglied-ID]|Diplomat (Muss Gildenleiter sein)|Entfernt das Mitglied mit der angegebenen ID aus deiner Server-Gruppe.|
|!addguild [API-Key] [GuildName]|TS-Team|Erstellt eine Gilden-Gruppe für die übergebene Gilde. Muss durch den API-Key des Gilden-Leiters verifiziert werden. WICHITG!! Das Tag der Gilde wird zum Namen der Server-Gruppe, da Duplikate vom TeamSpeak nicht unterstütz werden, dürfen keine Gilden mit gleichen Tags hinzugefügt werden. Für diesen Randfall muss noch eine Regelung gefunden werden.|
|AFK-Befehle|||
|!afk [(Dauer)]|Jeder|Du wirst in einen AFK-Channel gezogen, abhängig von der übergebenen Dauer.|
|!back|Jeder|Du bist nicht mehr AFK und wirst zurück in deinen Ausgangs-Channel gezogen.|
|Bot-Management||Verwalte, ob dich der Bot beim Betreten des Servers anschreiben soll.|
|!shutup|Ab Verifiziert|Du wirst der Mute Bot Gruppe hinzugefügt.|
|!ineedu|Ab Verifiziert|Du wist aus der Mute Bot Gruppe entfernt.|