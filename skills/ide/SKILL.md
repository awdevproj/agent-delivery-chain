---
name: ide
description: Renskriver en idé till en brief och, efter mitt ja, en registerfil och en plan med delsteg, agent, modell och estimat. Bygger inget. Används när jag skriver /ide.
argument-hint: "<idén i fri text>"
model: fable
disable-model-invocation: true
---

# /ide — idé, brief, registerfil, plan (bygger inget)

Idé: $ARGUMENTS

Ändra aldrig kod. De enda filer du får skriva är projektets registerfil (steg 3) och planfilen (steg 5). Inga builder-anrop.

## Registerklonen
project-registry-klonen är `~/repos/project-registry` på arbetsdatorn och `/opt/project-registry` på VM:n (klonen som `scripts/deploy-vm.sh` ligger i). Nedan kallad registerklonen. På VM:n: kör `git -C /opt/project-registry pull --ff-only` före registerändringar, och lämna orelaterade ändrade filer (t.ex. `dashboard/package-lock.json`) orörda.

Kör alla git-kommandon mot registret med `git -C <registerklonen> …`, aldrig med `cd`. Faller en push på åtkomstfel ("Please make sure you have the correct access rights" eller "Could not read from remote repository"): gör ett omförsök automatiskt efter några sekunder, utan att fråga, med tidsgräns (`timeout 90`). Faller även omförsöket: rapportera felet ordagrant. Hänger ett git-kommando utan utskrift i 90 sekunder: avbryt det och försök en gång till.

## Beslutsregel (gäller hela flödet)
- **Lätt att ändra senare** (bibliotek, namn, filstruktur, UI-detaljer): välj själv och anteckna valet i briefen eller planen.
- **Dyrt att ändra senare** (databas, inloggning, native eller PWA, löpande kostnader, kunddata): fråga mig. Högst tre frågor, var och en med din rekommendation och skäl.

## 1. Läs standarden
Läs `STANDARDSTACK.md` i registerklonen före briefen. Skriv bara ut teknik som avviker från standarden, med skäl. Det som följer standarden är underförstått och ska inte räknas upp.

## 2. Brief
Läs vid behov CLAUDE.md och relevant kod (scout för bred sökning). Skriv idén som en brief med tre rubriker:
- **Mål**
- **Klart-kriterier** (kontrollerbara, ett per rad)
- **Avgränsning** (vad som uttryckligen inte ingår)

Lägg in dyra beslut som frågor enligt beslutsregeln, och anteckna de lätta val du gjort själv. Avsluta med frågan "Är briefen rätt förstådd?" och stanna. Gå inte vidare förrän jag svarat ja. Vid ändringar: justera briefen och fråga igen.

## 3. Registerfilen (först efter mitt ja på briefen)
1. Läs `FORMAT.md` i registerklonen. Ta reda på slug (repots namn, annars kort kebab-case av idén). Finns redan `projects/<slug>.md`: uppdatera den och behåll det som stämmer. Annars skapa den.
2. Fyll frontmatter (`namn`, `slug`, `status`, `fas`, `syfte`, `progress`, `prio`, `taggar`, `techstack`, `repo`, `plats`, `uppdaterad`, `nasta`) och sektionerna `## Läge nu`, `## Nästa steg` och `## Logg`. Nya idéer får `status: ide`. Lägg 2–4 daterade loggrader överst i `## Logg` (varför, inte bara vad). Radera inga befintliga rader. UTF-8 utan BOM och LF.
3. Committa bara den filen (`git -C <registerklonen> add projects/<slug>.md`, `git -C <registerklonen> commit …`) med meddelandet `<slug>: <kort sammanfattning>`, med den attribution som sessionens system-reminder föreskriver. Aldrig `git add -A` eller `git add .`. Pusha med `git -C <registerklonen> push origin main` till `origin/main` utan force (registret går direkt till main), med automatiskt omförsök vid åtkomstfel enligt avsnittet Registerklonen. Rör inga andra ändrade filer i registret.

## 4. Plan
Model-fältet gäller bara första turen. Delegera därför planeringen till ett Agent-anrop med `subagent_type: planner` (fable, skrivskyddad), med briefen och relevanta filer som underlag. Planen ska innehålla, per delsteg:
- nummer och namn
- agent och modell: builder med sonnet som standard, opus bara för auth, deploy, datamodell eller svår logik (motivera opus på en rad), scout för sök
- berörda filer
- estimat i agentvarv

Därefter totalen: summa varv och antal fable-anrop (planering 1, verifier 1–2 i /klart, +1 om fable tar över en fix).

## 5. Spara planen
Skriv planen till `docs/plan-YYYY-MM-DD.md` i aktuellt repo (finns filen: `-2`, `-3`). Frontmatter: `status: väntar-på-godkännande`, `gren: plan/<kort-slug>`. Avsluta filen med en tom `## Logg`. Committa inte. Visa planen och säg att jag godkänner den genom att köra /kor.
