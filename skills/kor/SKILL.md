---
name: kor
description: Kör en godkänd plan delsteg för delsteg med builder och scout på en arbetsgren, med budgetkontroll. Används när jag skriver /kor.
argument-hint: "[sökväg till planfil]"
disable-model-invocation: true
---

# /kor — kör godkänd plan

## Beslutsregel (gäller hela körningen)
- **Lätt att ändra senare** (bibliotek, namn, filstruktur, UI-detaljer): välj själv och anteckna valet i planens `## Logg`.
- **Dyrt att ändra senare** (databas, inloggning, native eller PWA, löpande kostnader, kunddata): fråga mig. Högst tre frågor, var och en med din rekommendation och skäl. Ett dyrt beslut som planen inte redan täcker är ett skäl att stanna.

## Körsätt (gäller hela körningen)
- Kör builder, scout och fixer i förgrunden: Agent-anrop utan bakgrundsläge (aldrig `run_in_background` eller motsvarande). Svaret kommer då i samma tur.
- Avsluta aldrig en tur i väntan på en agent och skriv ingen statusrad om att du väntar.
- När en agent är klar: logga och gå direkt vidare till nästa delsteg, tills ett av stoppen under "Stanna och fråga mig om" inträffar.
- Svarar verktyget ändå att agenten startats i bakgrunden: säg det en gång i slutrapporten (verktyget saknar förgrundsläge i den här sessionen) och fortsätt direkt med nästa delsteg så fort resultatet kommer in.

## Start
1. Planfil: $ARGUMENTS, annars senaste `docs/plan-*.md`. Läs den.
2. Godkännande: kräver `status: godkänd` i frontmattern. Annars: sammanfatta planen och fråga om jag godkänner. Sätt `status: godkänd` först efter mitt uttryckliga ja i chatten. Inget ja betyder stopp.
3. Tröskel: läs `troskel_procent` i `~/.claude/delivery-budget.json`. Saknas filen eller fältet gäller 30. Säg vilket värde som används.
4. Gren: kontrollera `git branch --show-current`. Är den main eller master: skapa och byt till planens `gren`. Arbeta och committa aldrig på main.

## Per delsteg
1. Ett Agent-anrop med `subagent_type: builder`. Skicka `model: opus` bara om planen anger det för delsteget, annars gäller builders sonnet. Sök och utforskning går till scout, inte builder. Ge builder delsteget, berörda filer och klart-kriteriet. Builder får inte committa.
2. Läs `tool_uses` och `subagent_tokens` för anropet och räkna `tool_uses` som förbrukade varv.
3. Skriv i planens `## Logg`: delsteg, estimat, utfall (varv, tokens), status.
4. Avstämning: förbrukade varv hittills plus estimat för kvarvarande delsteg, mot totalestimatet.

## Stanna och fråga mig om
- den beräknade totalen överstiger totalestimatet med mer än tröskeln
- builder slår i maxTurns (resultatet markerat som partiellt eller avbrutet)
- filer utanför planens lista behöver ändras
- planen behöver göras om
- ett dyrt beslut enligt beslutsregeln behöver tas

Stopp betyder: redovisa läge och alternativ, vänta på mig, fortsätt inte. Ändra inte planen själv. Logga omgörningen först efter mitt ja.

## Avslut
När alla delsteg är klara: sammanfatta estimat mot utfall (varv, tokens), sätt `status: utförd` i planfilen och hänvisa till /klart. Kör inte verifier, committa inte och pusha inte.
