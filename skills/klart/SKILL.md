---
name: klart
description: Slutkontroll med obligatorisk verifier, max två verifier-körningar, sedan commit, push, registeruppdatering och deploy. Används när jag skriver /klart.
argument-hint: "[sökväg till planfil]"
disable-model-invocation: true
---

# /klart — verifiera, committa, pusha, registrera, deploya

Avsluta aldrig utan PASS. Stoppar du före PASS ska rapporten säga "Inte klart: ingen PASS".

## Start
Planfil: $ARGUMENTS, annars senaste `docs/plan-*.md`. Är aktuell gren main eller master: stanna och säg det.

## Körsätt (gäller hela körningen)
- Kör verifier, builder och fixer i förgrunden: Agent-anrop utan bakgrundsläge (aldrig `run_in_background` eller motsvarande). Svaret kommer då i samma tur.
- Avsluta aldrig en tur i väntan på en agent och skriv ingen statusrad om att du väntar.
- När en agent är klar: gå direkt vidare till nästa steg i skillen, tills ett av skillens stopp inträffar (andra FAIL, fråga om fable ska ta över, sudo vid deploy, misslyckad push/registeruppdatering/deploy, merge-frågan).
- Svarar verktyget ändå att agenten startats i bakgrunden: säg det en gång i rapporten (verktyget saknar förgrundsläge i den här sessionen) och fortsätt direkt med nästa steg så fort resultatet kommer in.

## Registerklonen
project-registry-klonen är `~/repos/project-registry` på arbetsdatorn och `/opt/project-registry` på VM:n (klonen som `scripts/deploy-vm.sh` ligger i). Nedan kallad registerklonen. På VM:n: kör `git -C /opt/project-registry pull --ff-only` före registerändringen, och lämna orelaterade ändrade filer (t.ex. `dashboard/package-lock.json`) orörda.

Kör alla git-kommandon mot registret med `git -C <registerklonen> …`, aldrig med `cd`. Faller en push på åtkomstfel ("Please make sure you have the correct access rights" eller "Could not read from remote repository"): gör ett omförsök automatiskt efter några sekunder, utan att fråga, med tidsgräns (`timeout 90`). Faller även omförsöket: rapportera felet ordagrant. Hänger ett git-kommando utan utskrift i 90 sekunder: avbryt det och försök en gång till.

## Verifiering
1. Kör Agent med `subagent_type: verifier`. Ge den planens klart-kriterier, berörda filer och projektets bygg- och testkommandon enligt CLAUDE.md. Svaret måste börja med PASS eller FAIL. Ett svar utan det räknas inte som PASS.
2. FAIL: skicka verifierns bevis ordagrant till builder (ett fixanrop, minimal ändring) och kör sedan verifier en gång till.
3. Max två verifier-körningar. Blir den andra också FAIL: stanna, visa båda FAIL-bevisen och fråga om fable ska ta över fixen. Det frågas en gång.
   - Ja: ett Agent-anrop med `subagent_type: fixer` (fable), med verifierns bevis ordagrant, sedan en sista verifier-körning. PASS leder till commit. FAIL betyder stopp och rapport, ingen commit.
   - Nej: stopp och rapport.

## Vid PASS: commit och push
1. Lägg till filer med explicita sökvägar, aldrig `git add -A` eller `git add .`. Orelaterade filer lämnas orörda och nämns.
2. Commit med kort meddelande i repots stil och den attribution som sessionens system-reminder föreskriver.
3. `git push -u origin <arbetsgren>`, utan force.

## Efter PASS och push: registret och deploy
1. **Registerfilen:** läs `FORMAT.md` i registerklonen och uppdatera `projects/<slug>.md`: `status`, `progress`, `fas`, `nasta`, `uppdaterad`, `## Läge nu` och `## Nästa steg` så de speglar läget, samt 2–4 nya daterade loggrader överst i `## Logg` (varför, inte bara vad). Skriv om `## Var var jag?` helt (först i brödtexten, efter frontmatter; raderna Datum, Gjort, Står, Nästa enligt FORMAT.md). Radera inga befintliga rader. UTF-8 utan BOM och LF.
2. **Registret:** committa bara den filen (`git -C <registerklonen> add projects/<slug>.md`, `git -C <registerklonen> commit …`) med meddelandet `<slug>: <kort sammanfattning>` och pusha med `git -C <registerklonen> push origin main` till `origin/main` utan force, med automatiskt omförsök vid åtkomstfel enligt avsnittet Registerklonen. Registret går direkt till main. Rör inga andra ändrade filer där.
3. **Deploy enligt skillen dev (steg 5–7):** på arbetsdatorn kör du `ssh my-server /opt/project-registry/scripts/deploy-vm.sh` (utan `-t`), på VM:n `/opt/project-registry/scripts/deploy-vm.sh` direkt. Går det igenom, verifiera med `curl -s https://portal.example.com/p/<slug>`: HTTP 200 och en rad från dagens logg i svaret. Kräver deployen sudo-lösenord (felet "a terminal is required"): stanna och skriv ut exakt det kommando som skillen dev anger, istället för att försöka vidare.
4. Misslyckas registeruppdateringen, pushen eller deployen: rapportera felet ordagrant och stanna. Rapporten ska då säga vad som är klart och vad som inte är det.

## Rapport och merge
1. Kort rapport, högst 6 rader: gren, commit-hash, antal verifier-körningar, varv och tokens mot estimat, registrets commit-hash, och om deploy och curl-verifiering gick igenom.
2. Merge till main: fråga alltid. Gör det aldrig utan mitt ja i den turen.
