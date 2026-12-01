---
name: dev
description: 'Används när jag skriver /dev eller "upp på dev", eller när ett projektjobb är klart. Uppdaterar registerfilen, pushar registret och projektrepot, deployar projektportalen och verifierar att det syns.'
---

# /dev — upp på registret, GitHub och projektportalen

"Upp på dev" betyder: registerfilen för projektet uppdateras, registret och projektrepot pushas, projektportalen deployas och resultatet verifieras. Pusha är standard. Förklara inte termen för användaren.

## Regler
- Skriv kort. Inga beröm, inga öppningsfraser. Ett steg i taget.
- Registerklonen är `~/repos/project-registry` på arbetsdatorn och `/opt/project-registry` på VM:n.
- Kör alla git-kommandon mot registret med `git -C <registerklonen> …`, aldrig med `cd`. Faller en push på åtkomstfel ("Please make sure you have the correct access rights" eller "Could not read from remote repository"): gör ett omförsök automatiskt efter några sekunder, utan att fråga, med tidsgräns (`timeout 90`). Faller även omförsöket: rapportera felet ordagrant. Hänger ett git-kommando utan utskrift i 90 sekunder: avbryt det och försök en gång till.
- Ange alltid exakt vilken terminalflik och vilken dator (arbetsdatorn om inget annat sägs) varje manuellt steg ska göras i.
- Registerfiler skrivs aldrig via Notepad + scp. Redigera direkt i registerklonen (eller via ssh på servern). UTF-8 utan BOM, LF-radbrytningar.
- Använd aldrig `git add -A`, `git add .`, `--force` eller `--no-verify`. Lägg till filer med explicita sökvägar. Orelaterade ändrade filer lämnas orörda och nämns.
- Inga hemligheter, nycklar eller lösenord i commits.
- Kör allt du kan själv. Be aldrig användaren kopiera och klistra git-kommandon ett i taget.
- Körs skillen i en chatt utan skal på datorn (bara filåtkomst): skriv registerfilen direkt i registerklonen, och ge sedan EN enda rad att klistra in i Claude Code på arbetsdatorn: `/dev <slug>`. Code gör resten.
- Byter ett projekt slug: ta bort den gamla registerfilen i samma commit som den nya läggs till. Fråga inte, säg bara vad som togs bort.
- Verifiera med curl, inte med webbläsarpanelen: panelen kan kräva godkännande per sidladdning.
- Stegen 5–7 (deploy, verifiera, rapport) körs ALLTID, också när steg 1–4 inte hade något att committa eller pusha. Stanna aldrig efter steg 3 med "inget att göra". Ett "upp på dev" slutar först när deployen är körd och sidan verifierad med curl.

## Steg
1. **Projekt:** ta reda på slug (repots namn eller aktuell projektfil i `projects/` i registerklonen). Är det oklart, fråga en gång.
2. **Registerfilen:** läs `FORMAT.md` i registerklonen. Uppdatera `projects/<slug>.md`: fält (status, fas, progress, `nasta`, `uppdaterad` med dagens datum), avsnittet Dokument, `## Läge nu`, `## Gjort` och `## Nästa steg` så de speglar läget, och 2–4 nya daterade loggrader överst i `## Logg` (`- YYYY-MM-DD — text`, skriv varför, inte bara vad). Skriv om `## Var var jag?` helt (först i brödtexten, efter frontmatter; raderna Datum, Gjort, Står, Nästa enligt FORMAT.md) så att nästa session kan börja direkt. Ta inte bort något som fortfarande stämmer. Skriv aldrig om eller ta bort befintliga loggrader. Ändra inte frontmatterns struktur.
3. **Registret:** `git -C <registerklonen> add projects/<slug>.md`, ingen annan fil (t.ex. lämnas `annat-projekt.md` ocommittad om den är ändrad). Commit med `git -C <registerklonen> commit` och meddelandet `<slug>: <kort sammanfattning>` och den attribution som sessionens system-reminder föreskriver. Pusha med `git -C <registerklonen> push origin main` utan force (automatiskt omförsök vid åtkomstfel enligt Regler). Avvisas pushen (`fetch first`): kör `git -C <registerklonen> pull --rebase --autostash origin main` och pusha igen utan force. Vid rebase-konflikt: stanna och rapportera.
4. **Projektrepot:** finns osparat eller opushat arbete från den här sessionen i projektets repo, committa och pusha det också: välj bara filer som hör till sessionen, commit i repots stil (`git log -5 --oneline`), `git push origin <aktuell gren>` utan force. Affärsprojekt ligger i organisationen `my-org`, personliga verktyg på kontot `my-user`. Är det oklart vad som hör till sessionen, fråga en gång. Avvisas pushen: rapportera, gör inget mer i det repot.
5. **Deploy:** på arbetsdatorn kör du själv `ssh my-server /opt/project-registry/scripts/deploy-vm.sh` (utan `-t`). På VM:n kör du `/opt/project-registry/scripts/deploy-vm.sh` direkt. Går det igenom, fortsätt till steg 6 utan att fråga. Stannar det på sudo ("a terminal is required" eller lösenordsfråga) saknas regeln för lösenordsfri omstart på servern: skriv då ut exakt det här och be användaren köra det själv, i ett terminalfönster på arbetsdatorn (sudo-lösenordet ligger i lösenordshanteraren): `ssh -t my-server /opt/project-registry/scripts/deploy-vm.sh`. Vänta på att användaren klistrar in utskriften.
6. **Verifiera:** när deployen visar BUILD_ID och 200 på hälsokontrollen, kör `curl -s https://portal.example.com/p/<slug>` och kontrollera HTTP 200 samt att en rad från dagens logg finns i svaret. Svarar adressen inte, säg det och be användaren öppna sidan i webbläsaren.
7. **Rapport (max 4 rader):** commit-hash för registret, commit-hash för projektrepot, adress https://portal.example.com/p/<slug>, och om verifieringen gick igenom.
