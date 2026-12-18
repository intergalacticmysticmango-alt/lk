# Designförslag — LK Publicidad

## Färgförslag för header + hero (implementerat i index.html)

### Palett
| Roll | Färg | Användning |
|---|---|---|
| Bakgrund | `#F7F6F2` | Hero-bas |
| Varm dimma | `rgba(217, 96, 74, 0.08)` | Koralltoning i hero (uppe höger) |
| Grön dimma | `rgba(27, 59, 50, 0.05)` | Motvikt i hero (nere vänster) |
| Bläck | `#161614` | Rubrik, hero-stycke (mörk nivå) |
| Dämpad text | `#4F4F48` | Hero-stycket (mörkare än `#575750`) |
| Varumärkesgrönt | `#1B3B32` / `#122822` | Kicker, primärknapp, länkar |
| Korall | `#D9604A` | *conectan*, glob, kicker-linje, hovrar |
| Djup korall | `#B8442F` | Text på ljus botten, hover på mejl |
| Ljus korall | `#F08A72` | Mörka sektioner |
| Mjuk korall | `#FBE7E1` | Urval (selection), taggbakgrund |

### Ändringar per element
- **Header:** halvtransparent `rgba(247, 246, 242, 0.92)` + `backdrop-filter: blur(10px)`; underkant neutral `#DFDCD4`.
- **Nav-länkar:** hover-understrykning i korall (`text-decoration-color: var(--coral)`), texten kvar grön.
- **Mobilmeny-knappen:** hover/focus får korall kant + ikon, korall fokusring.
- **Hero-bakgrund:** två subtila radiale gradients (korall-dimma uppe höger, grön-dimma nere vänster) över `#F7F6F2`.
- **Kicker-linjen:** grön → korall. Kicker-texten förblir djupgrön.
- **Plats-pillen:** behålls neutral `#EFECE6`; globen är korall.
- **H1:** oförändrad — `#161614` med *conectan* i `#D9604A`.
- **Hero-stycke:** färg `#4F4F48`.
- **Primärknapp (WhatsApp):** behålls djupgrön; grön hover `#122822` (ingen korall).
- **Mejlknappen:** hover får korall kant + text/ikon i `#B8442F`.
- **"Explorar…"-länken:** grön text, pilen `↓` är korall (`.hero-explore-arrow`).
- **Selection:** `::selection` med `#FBE7E1` bakgrund, `#161614` text.
- **Taggar (kort):** en utvald tagg per praktikkort får `.tag-highlight` (`#B8442F` på `#FBE7E1`).

### Korallbalans
Max 3 synliga korallelement samtidigt i hero: *conectan*, globen och kicker-linjen. Resten aktiveras vid hover/selection. Korall förblir signatur-accent, inte basfärg.

### Kontrast (WCAG AA)
- `#D9604A` på `#F7F6F2`: 3,39:1 — godkänt för stor rubrik och grafiska element.
- `#B8442F` på `#F7F6F2`: 4,97:1 — godkänt för liten text.
- `#F08A72` på `#14221E`: 6,72:1 — godkänt för liten text på mörk botten.
- `#B8442F` på `#FBE7E1`: 4,51:1 — godkänt för liten text.

## Tidigare förslag (redan implementerat)
- Ordret "conectan" ändrat från grön (`#1B3B32`) till korall `#D9604A`.
- Korall på sektionernas ikoner (`.section-eyebrow svg`), casens monotext, siffrorna i "Cómo trabajamos", pillar-num, FAQ plus-tecken, footer-hover, mejlknappens hover.
- Korall på jordgloben i hero-pillen.

## Avvisat / bakat (senaste rundan)
- Följande ändringar gjordes men **backades efter användarens feedback** (designen förstördes) och är **inte** aktuella:
  - Primärknapp "Conversemos por WhatsApp" + mejl som textlänk i stället för två knappar.
  - Caselänk flyttad till vänsterkolumnen med text "Ver caso Karinita ↓".
  - Sista meningen i hero-stycket som egen, mörkare rad.
  - Nav-punkt "Contacto".
  - Eyebrow "Capacidades" → "Servicios".
  - Aktiv nav-markering vid scroll (IntersectionObserver).
  - Skip-länk "Saltar al contenido".
  - `prefers-reduced-motion`.

## Övriga förslag (ej beslutade)
- **Tone of voice/copy:** ev. skarpare rubrik eller kortare brödtext.
- **Proof:** lägga till riktig social proof (kundlogotyper, resultat) i hero om material finns.
- **Nav:** "Casos" (plural) leder till ett enda case — överväg "Caso Karinita" eller fler cases.
