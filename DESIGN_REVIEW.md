# Designanalys och prioriterade förbättringsförslag — LK Publicidad

Granskning av `index.html` (startsida), `karinita.html` (case-sida) och `DESIGN_PROPOSALS.md`. Sidan renderad i Chrome på desktop (1440 px) och mobil (390 px). Mobilen har inget horisontellt overflow och helhetsintrycket är starkt: tydlig editorial typografi, konsekvent färgpalett och bra rytm mellan ljusa/mörka sektioner.

Förslagen nedan är sorterade efter prioritet.

## Hög prioritet

1. **Primärknapparnas kontrast klarar inte WCAG AA** — ✅ **Åtgärdad: mörk text `#161614` på korall (5,57:1), hover `#F08A72` (7,44:1)**
   - `.btn-primary` (rad 424–441) och den korallfärgade `.btn-light` i CTA-sektionen (rad 1019–1023) hade ljus text `#F7F6F2` på korall `#D96F69` = **3,02:1**. För 15 px semibold text krävs 4,5:1.
   - Åtgärd: mörk text `#161614` på korallen (5,57:1) med ljusare hover `#F08A72` (7,44:1) för bibehållen kontrast. Påverkar både hero-CTA och avslutande CTA.

2. **Casets bild är en extern stockbild, inte kundens arbete**
   - Bilden i caset är en Unsplash-URL (rad 1251) föreställande glass på burk, hårt nedtonad. För en byrå som säljer varumärkesarbete underminerar det trovärdigheten i det enda caset.
   - Åtgärd: ersätt med riktiga bilder från Karinita-projektet (före/efter, skärmdumpar, förpackning). Det löser samtidigt externt beroende, prestanda och varumärkesrisk.

3. **Social proof saknas helt**
   - Det finns inga kundlogotyper, citat, siffror eller resultat någonstans på sidan, trots att hero utlovar "socio estratégico" och "medición real".
   - Åtgärd: lägg in en diskret remsa med kundlogotyper eller 2–3 korta resultat/citat direkt efter hero eller caset. Även 1–2 siffror i hero skulle styrka budskapet.

4. **Delningsbild (OG) och favicon är inte anpassade** — ✅ **Åtgärdad: `og-image.png` (1200×630), `favicon.ico` (16/32/48), `favicon-32x32.png`, `favicon-192x192.png`, `apple-touch-icon.png` (180×180), `site.webmanifest` + `summary_large_image` på båda sidorna**
   - `og:image` var `LK_Mono.png` (493×326 logotyp, rad 16), `twitter:card` var `summary` (rad 17), och favicon var samma liggande logotyp (rad 10).
   - Åtgärd: skapad 1200×630 OG-bild med rubrik + varumärke, `summary_large_image`, kvadratisk favicon/apple-touch-icon och uppdaterade meta-taggar i `index.html` och `karinita.html`.

## Medelprioritet

5. **Servicekorten ser klickbara ut men är inte länkar**
   - Korten har `↗`-pil (rad 725–729, 1323 m.fl.) och lyfter vid hover (rad 692–695), men är inte klickbara. Det skapar förväntan som inte infrias.
   - Åtgärd: antingen gör korten till länkar (t.ex. till `#contacto` med förifyllt ämne) eller ta bort pilen och hover-lyftet.

6. **Singular/plural-mismatch i case-sektionen**
   - Navigationen säger "Casos" (rad 1193), rubriken "Historias de marca en movimiento" (rad 1241) och caset har index "01 /" (rad 1254) — men det finns bara ett case.
   - Åtgärd: antingen lägg till 2–3 case eller ändra copy till singular och ta bort "01 /"-numreringen. Påverkar upplevd trovärdighet och förväntan.

7. **Teambild saknar mänskliga ansikten**
   - "Personas al frente" (rad 1436–1453) är tre textkort utan porträtt. På en personlig byråsajt är teamet en av de starkaste förtroendesignalerna.
   - Åtgärd: lägg till porträtt (eller åtminstone initialer/roller med mer visuell karaktär) och eventuellt LinkedIn-länkar.

8. **För liten brödtext och etiketter**
   - Flera korttexter ligger på 0,92–0,95 rem (rad 806, 847, 929, 740) och `.mono` på 0,72 rem (rad 143–148), vilket blir ~11,5 px för versala etiketter.
   - Åtgärd: höj brödtext till minst 1 rem och mono-etiketter till ~0,78–0,8 rem. Storleken syns särskilt i praktikkorten och FAQ på mobil.

9. **Bildoptimering och laddning av caset**
   - Casets `<img>` saknar `loading="lazy"`, `srcset`/`sizes` och serveras alltid i 1600 px bredd (rad 1251), även på mobil.
   - Åtgärd: lokala WebP/AVIF i flera bredder med `srcset`, `sizes` och lazy loading. Byt gärna även Google Fonts-länken (rad 82) mot självhostade/subset:ade typsnitt eller minst färre vikter för snabbare första rendering.

10. **Överläggningen på casets bild är för tung**
    - `filter: brightness(0.76)` (rad 502) plus mörk gradient (rad 508–513) gör att själva bilden knappt syns.
    - Åtgärd: lättare basfilter och en lokal scrim bakom texten (eller gradient som bara täcker vänster sida) så att bilden får visa arbetet.

11. **Footern är för tunn för en regional byrå** — ✅ **Åtgärdad: footer utbyggd med varumärkesblock, snabbnavigering, WhatsApp-telefon, e-post och region**
    - Footern (rad 1524–1533) innehöll bara copyright, en slogan och e-post. Telefon, ort/område, sociala kanaler eller juridisk information saknades.
    - Åtgärd: kompletterad med telefon/WhatsApp (från befintlig kontaktinfo), "Guatemala · Centroamérica · México", snabbnavigering och en tydligare bottenrad. Inga påhittade sociala länkar lades till eftersom inga officiella URL:er finns i projektet.

## Låg prioritet

12. **Hover-feedback på avslutande e-postlänk**
    - `.closing-email-link:hover` (rad 1049–1053) behåller samma textfärg som grundläget; bara understrykning ändras. Ge den en tydlig färg-/opacitetsförändring för konsekvens med hero-länken.

13. **Inline-stilar på sektionsetiketter**
    - FAQ (rad 1460) och CTA (rad 1503) har långa `style="..."`-attribut som duplicerar `.section-eyebrow`. Flytta till en gemensam klass för enklare underhåll.

14. **Dokumentation och CSS-tokens har glidit isär**
    - `DESIGN_PROPOSALS.md` anger korall `#D9604A` och "primärknapp behålls djupgrön" (rad 14, 28), medan koden använder `#D96F69` och korall knapp (rad 97, 424–430). Uppdatera dokumentet eller koden så designbesluten är enhetliga.

15. **Logotypen förlitar sig på `mix-blend-mode: multiply`**
    - `.brand img` (rad 242) använder multiply över en halvtransparent, blurrad header. Fungerar på ljus bakgrund men är sköra om bakgrunden ändras. En SVG-logotyp (eller säkerställd transparent PNG) ger skarpare rendering i alla storlekar.

*Not:* Tidigare avvisade punkter i `DESIGN_PROPOSALS.md` (skip-länk, `prefers-reduced-motion`, aktiv nav-markering m.fl.) har utelämnats.
