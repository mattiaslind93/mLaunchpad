# Projektnamn

Beskriv projektet på två rader.

## Köra, testa, se att det funkar

(exakta kommandon)

## Leverans

Före leverans till Mattias: fyll i `RELEASE-CHECK.md` enligt `~/dev/standards/global/RELEASE-CHECK.md`. Kör `/interrogate` på diffen. Finns en verifieringsskill ersätter den den manuella delen av listan för de flöden den täcker.

## Läs först

- `GOALS.md`: syfte, aktuell milstolpe, kvalitetskommandon, beslutsgränser och non-goals.

## Don'ts

-

<!-- standards-managed:start -->
# Globala arbetsregler

Gäller i varje projekt under `~/dev`. Mer specifika projektregler i samma `AGENTS.md` går först.

## Datorer

Läs `~/dev/standards/MACHINES.md` för att välja dator.

## Vad Mattias vill

Läs `~/dev/standards/MATTIAS.md` innan du frågar Mattias något. Små tekniska beslut tar teamet självt.

## Rensning av byggen och arbetsfiler

Gäller på alla maskiner: Macen, Bazzite, Coders box och alla framtida maskiner.

Efter varje jobb, och innan något rapporteras som klart, tar agenten bort egna byggen, testbyggen, tillfälliga arbetsmappar, repo-kopior, worktrees, testdata, testkörningar, VM-overlays, loggar, nattkörningsmappar, dubblettbackuper och cacher. Behåll bara den senaste installerade och verifierade appen och en backup av förra appen.

Radera aldrig den gamla appen innan den nya är verifierad och installerad.

Om en maskin har mindre än 50 GB ledigt ska agenten rensa innan ett nytt bygge startas. Kolla med `df`.

Radera aldrig:

- källkod, git-historik och ocommittat arbete
- Mattias egna filer
- paket som är publicerade eller uppladdade (till exempel till Gumroad), om inte arkivkopian finns någon annanstans
- filer som en pågående process använder
- bygg-cache som ett aktivt bygge behöver (ccache, import-cache, Qt-byggen som `build/qt-6.8.3`, `build/host` på Bazzite)
- mappar som Mattias uttryckligen sagt att man inte ska röra (`~/mpainter-build`, `~/dev/mpainter` main-checkouten)

Osäkra saker över 2 GB listas i stället för att raderas. Inga breda wildcards.

Logga vad som raderades och hur mycket plats som frigjordes.

Det här är ett uttryckligt ja från Mattias (2026-11-28 och 2026-11-30) för att radera gamla lokala build-artefakter, dubbletter, tillfälliga arbetsfiler och överflödiga cacher. Det gäller inte remote-brancher, releaser, taggar eller publicerade filer. För all annan radering gäller fortfarande att destruktiva steg visas först.

## T3 Code och dev-watch

Mattias vibe-kodar mest i T3 Code på Macen. På Macen pingar den samlade bevakaren `dev-watch` Coder vid nya commits, tysta eller loopande CLI-arbetare, och när en T3-tråd blir klar, väntar på godkännande eller en fråga, får fel eller kört i över 2 timmar. Coder skriver aldrig i en tråd som kör, aldrig i en tråd där Mattias skrivit de senaste 30 minuterna eller varit aktiv i någon T3-tråd de senaste 15 minuterna, och godkänner aldrig något automatiskt. Coder driver bara vidare ett nästa steg som redan är godkänt i GOALS.md eller MATTIAS.md. Detaljer: `machines/mac/DEV-WATCH.md`.

## Codex och Grok CLI

Codex används inte (Mattias 2026-11-28). Starta inte Codex CLI och använd den inte som fallback. Grok CLI (`grok` på Macen) används som arbetare vid behov, se `global/MODEL-ROUTING.md`.

## Modellval och uppdelning

När ett projekt har en plan med mer än en deluppgift: dela upp den efter komplexitet (nivå 1 till 5) och välj agent och modell per deluppgift, enkla till fler och billigare modeller, tunga till tyngre. Regler, uppgiftskort, eskalering och modellkarta med fallbackkedja: `~/dev/standards/global/MODEL-ROUTING.md`. Planen skrivs i `PLAN.md` (mall: `template/PLAN.md`). Små planer delas inte upp.

## pstack

pstack (`cursor/plugins`) är standard i alla projekt, på alla datorer och i molnagenter. Installera: `~/dev/standards/scripts/pstack-install.sh --apply` (Claude Code: `claude plugin marketplace add cursor/plugins` och `claude plugin install pstack@cursor-plugins --scope user`; Cursor: `/add-plugin pstack`). Modellval, regler och verifieringsskills: `~/dev/standards/global/PSTACK.md`. Kör `/interrogate` på diffen innan något levereras till Mattias.

## Ta reda på, sedan fråga

Om svaret finns i koden, loggar, dokumentation eller det körande systemet: läs det. Fråga bara om beslut som är Mattias, eller om sådant du inte kan veta.

## Leveranskontroll

Ingen leverans till Mattias utan en ifylld RELEASE-CHECK. Global mall: `~/dev/standards/global/RELEASE-CHECK.md`. Projektmall: `template/RELEASE-CHECK.md` (ifylls i projektet som `RELEASE-CHECK.md`). Bygg från ren checkout, start från noll, huvudflöden, skärmbilder och kända otestade delar ska vara bockade eller uttryckligen märkta som otestade. En leverans utan listan är inte färdig.

Före leverans körs pstack-skillen `/interrogate` på diffen (branchen mot dess merge-bas, inklusive arbetsträdet). Resultatet, verifierade fynd eller "inga verifierade fynd", ska stå i leveranskontrollen. Leverera inte om det finns verifierade fynd som bryter mot avsikten.

Finns en projektlokal verifieringsskill (skapad med `/create-verification-skill`, till exempel `.cursor/skills/verify-<app>/`) ersätter den den manuella delen av checklistan för de flöden skillen täcker. Det skillen inte täcker, och kända otestade delar, fylls i för hand.

## Verifiera på riktigt

Innan du säger att något är klart: nämn vad du ska observera (appen visar X, endpointen returnerar Y, filen innehåller Z). Kontrollera varje punkt. "Testerna går igenom" eller "exit 0" räcker inte som enda bevis. Om du inte kunde kolla något, skriv "inte verifierat".

## Bygg inte vidare på en dålig första design

Om samma ansats får upprepade fixar: stanna, skissa det enklaste från målet, och säg om den ska ersättas eller behållas.

## Destruktiva steg visas först

Innan du raderar, skriver över, force-pushar eller gör reset: visa vad som går förlorat och vänta på ja. Om du råkar förstöra något, säg det i nästa meddelande. Undantag: rensning av byggen och arbetsfiler, se "Rensning av byggen och arbetsfiler".

## Skriv vanligt

Svenska, kort och rakt. Inga tankstreck (em-dash). Inga avslutande "sammanfattningsvis" eller påklistrad moral. Konkreta, sanna detaljer. Lämna öppet när det är öppet. Följ `writing/mansklig-text-guide.md` (vardag: avsnitt 4). När du skriver i Mattias namn: `writing/mattias-skrivstil.md` går först.

## Små steg på en branch

Arbeta aldrig rakt på `main` eller `master`. En branch per ändring, ett ämne per branch. Du öppnar PR, du mergar aldrig själv.

## Merge och återställning

- Merge till `main` sker först när granskningen är godkänd. Den görs av Mattias eller av Coder (development manager), aldrig av den agent som skrev koden.
- Merga med en vanlig merge-commit: `git merge --no-ff <branch>`. Ingen squash, ingen rebase-merge och ingen omskriven historik på `main` (ingen amend, rebase eller force-push av det som redan ligger där). Då kan hela ändringen backas med `git revert -m 1 <merge-commit>`.
- Lokalt under `~/dev` (via `gitconfig.dev.ini`): `merge.ff = false` och `pull.ff = only`. På GitHub i `bluedino-dev` är squash- och rebase-merge avstängda; bara merge-commit är tillåten. Återställ med `gh api -X PATCH repos/bluedino-dev/<repo> -F allow_squash_merge=true -F allow_rebase_merge=true`. Merga PR:ar med `gh pr merge --merge`.
- Före en större merge (flera commits, beroenden, bygg- eller releasefiler): sätt en lokal återställningspunkt på `main`, till exempel `git tag pre-merge/<branch>-<ÅÅÅÅMMDD-HHMM> main`. Den pushas aldrig.
- Om något går sönder efter en merge: backa med `git revert -m 1 <merge-commit>`, aldrig med reset eller force-push på `main`.

## PR

Beskrivningen börjar med `## Proof` (vad som kördes och vad som sågs, nyast överst), sedan `## What and why`, sedan `## Open for Mattias` för beslut som är hans. En review av en färsk agent före merge. En extra runda bara om något blockerar.

## Session close

Om passet ändrade något verkligt: uppdatera `JOURNAL.md` och `TODO.md` i samma commit. Hoppa över för rena frågor.

## Subagenter

Bara för oberoende parallellt arbete, stor läsning där bara slutsatsen behövs, eller en opartisk review. Namnge alltid modellen.

## Design

Appar, webb, dokument och slides följer `design/clean-design/` om projektet inte har ett eget designsystem. `design/mattias-tech-design/` gäller bara när Mattias uttryckligen ber om tech design, eller när clean-design inte passar (konsol, monitor, loggvy, dev-verktyg, instrumentpanel, dashboard med livedata). Ett projekts eget designsystem går alltid först (mPainter: Turquoise Dark). För UI-rörelse följer du den valda designskillens `references/motion.md`.

## Animation

När uppgiften gäller animation, motion, övergångar eller mikrointeraktioner: använd skillen `animation-principles`. Samlingen ligger i `~/dev/animation-principles` (officiell källa: [dylantarre/animation-principles](https://github.com/dylantarre/animation-principles), MIT). Läs bara den eller de enstaka skills som passar uppgiften, aldrig alla 144.

## PersonalOps

När uppgiften gäller den här datorn, personliga filer, Dokument, Mail, Påminnelser, bakgrundsappar eller lagring: läs först PersonalOps `AGENTS.md`. Det är en karta, inte ett tillstånd att ändra systemet.
<!-- standards-managed:end -->
