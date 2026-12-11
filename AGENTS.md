# AGENTS.md: Zelfcentrerende houder voor de UV-printer

Instructies en achtergrond voor AI-agents (en mensen) die aan deze repository werken.

De namen van de onderdelen (frame, vak, tussenwand, kern, lange veer/eindveer, veersleuf, brug, bumper, groeven,
invoerschuinte, schroeflip) staan in README.md. Gebruik die namen.

## Wat is dit
Een 3D-printbare houder zonder bodem die **5 doosjes** vasthoudt (nominaal 90 x 90 x 22 mm, gemeten 90,5-91,5 x 21-23 mm),
staand op hun zijde van 90 x 22 mm, op het bed van een **UV-printer** (maximale printhoogte 100 mm). De doosjes staan
**direct op het printbed**, dus de houder heeft geen bodem. Geprinte veren met geribbelde bumpers centreren elk doosje
in beide richtingen, zodat elk doosje op dezelfde plek staat voor de UV-print. De houder wordt vastgeschroefd met **4 x M4**
op een raster van **100 x 200 mm**.

## Bestanden
| Pad | Wat |
|---|---|
| `model/selfcenter_holder_5x_v14.sc` | Parametrisch SolidCraft-ontwerp: **de bron**. Pas dit bestand aan. |
| `model/selfcenter_holder_5x_v14.step` | STEP-export voor andere CAD-programma's (niet parametrisch) |
| `print/selfcenter_holder_5x_v14.3mf` / `.stl` | Printklare mesh, ligt plat op Z = 0 |
| `images/` | Voorbeeld, gemeten close-up van een vak, detail van een geribbelde bumper |
| `archive/` | Testprint met 2 vakken (veren 1,2 vs 0,8 mm, magneetvariant) en het bouwscript van v1 |

## Huidig ontwerp (v14)
- Totaal 112 x 212 x 15 mm (frame 105,6 x 166,1 mm plus 4 schroeflippen). Framehoogte `H` = 15 mm.
- 5 vakken van 94 x 24,5 mm met een steek van 32,5 mm langs Y.
- **Lange zijden:** twee veersleuven van 45,5 mm per zijde, gescheiden door een brug van 3 mm; veerwand 0,8 mm (`leaf`), sleuf 2 mm (`slot`).
  Twee bumpers per zijde, 8 mm breed, 2 mm hoog, **24 mm van de hoeken van het vak** (`cdist`), bewust niet in het midden van hun veer.
  Afstand tussen tegenoverliggende bumpers is 20,5 mm, dus doosjes van 21-23 mm worden gecentreerd.
- **Korte kanten:** één eindveer per kant, wand 0,8 mm (`leafE`), sleuf 1,5 mm (`slotE`), één bumper in het midden.
  Afstand tussen de eindbumpers is 90,0 mm, dus doosjes van 90,5-91,5 mm worden gecentreerd.
- Elke bumper heeft 2 verticale groeven (1 x 0,6 mm, dus 3 ribbels) en bovenop een invoerschuinte van 1,5 mm.
- **Bevestiging:** 4 schroeflippen aan de korte kanten, 5 mm dik, gaten van 4,5 mm voor M4, op x = +/-50 en y = +/-100 mm.

## Belangrijkste parameters (gebruikersparameters in SolidCraft)
`bx` 91, `by` 21,5 (nominale doosmaten waar het vak omheen gebouwd is), `clr` 1,5 (speling per zijde in het vak), `bump` 2,
`bw` 8, `n` 5 vakken, `H` 15, `leaf`/`leafE` 0,8, `slot` 2, `slotE` 1,5, `web` 3, `cdist` 24 (bumper tot hoek),
`gw`/`gd`/`gsp` breedte/diepte/afstand van de groeven, `sd` 4,5 (schroefgat), `sp` 100 (schroefraster: gaten op x = +/-sp/2, y = +/-sp), `sT` 5 (dikte van de lip).
Afgeleid: `cx = bx + 2*clr`, `cy = by + 2*clr`, `bsp = cx - 2*cdist - bw`, `Ls = cx/2 - web/2`, `slc = (web+Ls)/2`.

Onderdrukt in de tijdlijn maar bewaard, zodat ze weer aan kunnen: magneetlippen op de hoeken (gaten van 19,5 mm met een bodem van 1 mm),
schroefgaten door het frame op een vierkant van 100 x 100 mm, en de testverdunningen van 0,8 mm.

## Zo pas je het aan (agents)
1. Open `model/*.sc` in SolidCraft (de MCP-server opent alleen bestanden uit zijn toegestane mappen; kopieer het bestand daar eerst naartoe).
2. Wijzig parameters met `parameters.change`; pas de geometrie liever niet rechtstreeks aan. Patronen en spiegelingen volgen de parameters.
3. Reken vóór elke wijziging het verwachte volume met de hand uit en geef het aan `batch` mee als `expect`. Elke versie tot nu toe klopte tot op 0,001 %.
4. Exporteer met `file.export {lay_on_print_faces:true, quality:"fine"}` naar `.3mf` + `.stl`, ook naar `.step`, en `save` het `.sc`-bestand. Verhoog het versienummer.
5. Maak de voorbeeldafbeeldingen in `images/` opnieuw.

## Printen
Gewoon **PLA** is prima. Geen support nodig; print plat zoals geëxporteerd. Gebruik M4 x 10 schroeven voor de lippen van 5 mm.

## Geschiedenis
v1 één bumper per wand -> v2-v4 dubbele bumpers, gesplitste veren over de volle lengte -> v5 geribbelde bumpers -> testprint met 2 vakken (1,2 vs 0,8 mm),
magneetlippen -> v6 bereik 90,5-91,5 mm -> v7-v9 M4-lippen (raster 100 x 200) -> v10 bereik 21-23 mm -> v11 alle veren 0,8 mm ->
v14 bumpers op de lange zijden naar 24 mm van de hoeken, veren op volle lengte gehouden.
