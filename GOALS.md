# Mål

Fyll i det här när projektet startas. Coder och andra agenter läser filen för att förstå vad som ska byggas, hur det verifieras och vilka beslut som är Mattias.

## Syfte och målbild

Vad projektet ska uppnå för Mattias. Två till fyra meningar: vem det är till för och vilket problem det löser.

## Aktuell milstolpe

Vad som byggs just nu, och när den här milstolpen är klar. Beskriv ett konkret, observerbart resultat. Sätt bara ett datum om det redan finns ett.

## Plan och modellval

Planen med uppgiftskort ligger i `PLAN.md`. Uppdelning efter komplexitet och val av agent och modell per kort följer `~/dev/standards/global/MODEL-ROUTING.md`. Planen får inte ändra syfte, milstolpe eller non-goals i den här filen.

## Kvalitets- och testkommandon

Exakta kommandon att köra innan något kallas klart. Skriv vad som ska synas efter varje kommando.

```
(kommando)
(vad som ska synas)
```

## Beslutsgränser

Coder (development manager) får göra utan att fråga, enligt Mattias stående ja:

- Vanlig implementation, refaktorering och tester på en egen branch, aldrig direkt på `main` eller `master`
- Granska, bygga och testa på alla plattformar och sammanfatta resultatet
- Pusha till feature-brancher
- Öppna pull requests
- Merga till `main` när granskningen är godkänd, med en merge-commit (`git merge --no-ff`) som kan backas med `git revert -m 1`. Ingen squash och ingen omskriven historik. Före en större merge sätts en lokal återställningspunkt på `main` som aldrig pushas.
- Uppdatera `JOURNAL.md` och `TODO.md` vid session close

Kräver Mattias ja:

- Publicering, Gumroad, signering, taggar och releaser, eller annat som syns utåt
- Force-push, radering, reset och andra destruktiva steg
- Köp och nya betalda abonnemang. Helst inga köp alls: välj gratis eller billigast, och bara verktyg och abonnemang som redan finns.
- Ändra syfte, milstolpe eller non-goals i den här filen

## Non-goals

Vad som uttryckligen inte ska byggas eller göras i den här milstolpen.
