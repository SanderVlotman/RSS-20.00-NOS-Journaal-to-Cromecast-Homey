# Projectgeheugen & Sessie-overdracht

## Werkwijze bij start van een sessie
- Lees altijd eerst `STATUS.md` om te zien waar we gebleven zijn.
- Vraag niet om oude chatgeschiedenis; baseer je op `STATUS.md` en de huidige codebase.
- Werk token-zuinig: korte antwoorden, lees alleen bestanden die je nodig hebt.

## Regels voor sessie-afsluiting (bij "sluit sessie af" of "update status")
1. Werk `STATUS.md` bij met een beknopte overdracht (maximaal 60 regels) met exact deze kopjes:
   - **Laatst afgerond:** wat werkt nu, welke bestanden zijn aangepast
   - **Architectuur & keuzes:** beslissingen die niet opnieuw bedacht hoeven te worden
   - **Bekende bugs / aandachtspunten:** waar we tegenaan liepen
   - **Volgende stap:** de exacte eerste actie voor de volgende sessie
2. Geen volledige codeblokken of ruwe chatlogs in `STATUS.md`; verwijs naar bestandsnamen en functies.
3. Controleer dat er geen gevoelige gegevens (API-keys, `.env`-waarden) in `STATUS.md` staan.
4. Voer daarna `git add STATUS.md`, `git commit -m "chore: update sessiestatus"` en `git push` uit. Zijn er andere openstaande codewijzigingen, vraag dan eerst bevestiging.
5. Geef daarna alleen een korte bevestiging, geen samenvatting.

Wees voorzichtig met code.
