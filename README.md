# Träningslogg

En träningslogg för volleyboll som fungerar som app i mobilen. Du ser dagens pass, fyller i vikt och reps för varje set och följer hur du blir starkare. Programmet går att ändra direkt i appen.

## Så fungerar det

- Appen är en enda sida (`index.html`) som ligger på GitHub Pages.
- Allt sparas först i telefonen, så appen fungerar utan internet. När du är uppkopplad synkas passen till Supabase, så att samma data finns på alla dina enheter.
- Du loggar in med en personlig kod som du skriver in en gång per enhet. Koden finns inte i den här koden eller i repot. Supabase sparar bara en hash av den.
- `sw.js` gör att appen startar även utan nät. Höj `VERSION` i `sw.js` när du ändrar filerna, så att telefonerna hämtar den nya versionen.

## Följ-sidan

`folj.html` är en sida som bara kan läsa. Den visar om ett pass pågår, hur länge det har hållit på, ungefär när det är klart och veckans pass. Den öppnas med en egen delningskod (`folj.html#t=KOD`), inte med inloggningskoden, och anteckningar skickas aldrig till den.

## Supabase

Projektet `traningslogg` har tabellerna i det privata schemat `tl`, som inte nås direkt via API:t. Appen anropar bara två funktioner, och båda kontrollerar koden:

- `public.tl_pull(p_key, p_since)` hämtar pass och program som ändrats sedan en viss tidpunkt.
- `public.tl_push(p_key, p_docs)` sparar ändringar. Den senaste ändringen vinner.
- `public.tl_follow(p_token)` används av följ-sidan. Den läser programmet och de senaste fyra veckornas pass, utan anteckningar.

Nyckeln i `index.html` är Supabase *publishable key*, som är gjord för att ligga öppet i en webbsida.
