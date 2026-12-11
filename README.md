# Digitalli box holder: zelfcentrerende houder voor de UV-printer (5x)

3D-printbare houder zonder bodem die vijf doosjes van 90,5-91,5 x 21-23 mm (op hun kant staand) op het bed van een
UV-printer centreert. Dat gebeurt met geprinte veren en geribbelde bumpers. De houder wordt met 4 x M4 bevestigd op een raster van 100 x 200 mm.

![voorbeeld](images/preview_5x_v14.png)
![vak](images/pocket_detail_v14.png)

- Printen: `print/selfcenter_holder_5x_v14.3mf` (gewoon PLA, geen support nodig)
- Aanpassen: `model/selfcenter_holder_5x_v14.sc` (SolidCraft, volledig parametrisch)

## Onderdelen en namen

| Naam | Wat het is | Parameters |
|---|---|---|
| **Frame** | De hele geprinte houder: een 15 mm hoge rechthoek zonder bodem die plat op het printbed ligt. | `H`, `TX`, `TY` |
| **Vak** | Een van de 5 doorlopende openingen waar een doosje in staat (94 x 24,5 mm). Geen bodem, dus het doosje staat op het bed. | `n`, `bx`, `by`, `clr`, `cx`, `cy` |
| **Tussenwand** | De wand tussen twee naast elkaar liggende vakken. Hierin zitten twee veren rug aan rug, één per vak. | `div`, `pitch` |
| **Kern** | Het massieve midden van een tussenwand (en van de lange buitenwanden) waar de veren aan vastzitten. | `back`, `outer` |
| **Buitenwand** | De massieve buitenrand van het frame: `outer` aan de lange zijden, `outerE` aan de korte kanten. | `outer`, `outerE` |
| **Lange veer** | Een dunne, buigzame wand (0,8 mm) langs de lange zijde van een vak, met een sleuf erachter zodat hij kan buigen. Elke lange zijde heeft er twee, gescheiden door de **brug**. | `leaf`, `Ls` |
| **Eindveer** | Dezelfde buigzame wand aan de korte kant van een vak, één per kant. | `leafE` |
| **Veersleuf** | De spleet van 2 mm (lange zijde) of 1,5 mm (korte kant) achter een veer, zodat die kan uitwijken. Bepaalt ook hoe ver de veer kan veren. | `slot`, `slotE` |
| **Brug** | Het massieve stukje van 3 mm in het midden van elke lange zijde, tussen de twee lange veren. Beide veren zijn hieraan verankerd. | `web` |
| **Bumper** | Het verhoogde blokje (8 mm breed, 2 mm hoog) op een veer dat het doosje raakt. Tegenover elkaar liggende bumpers duwen het doosje naar het midden. Bumpers op de lange zijde zitten 24 mm van de hoeken van het vak; bumpers aan de korte kant zitten in het midden. | `bump`, `bw`, `cdist`, `bsp` |
| **Groeven / ribbels** | Twee verticale groeven (1 x 0,6 mm) in het contactvlak van elke bumper, zodat er 3 ribbels overblijven die het doosje vasthouden. | `gw`, `gd`, `gsp` |
| **Invoerschuinte** | De afschuining van 1,5 mm boven op elke bumper, zodat een doosje er van bovenaf in glijdt zonder te haken. | (vast 1,5 mm) |
| **Schroeflip** | De 4 afgeronde lipjes van 5 mm dik aan de korte kanten, elk met een gat voor M4, op een raster van 100 x 200 mm. | `sT`, `sd`, `sp`, `sR` |
| **Hoekafronding** | De afgeronde buitenhoeken van het frame (4 mm). | (vast 4 mm) |

Standaard uitgeschakeld in het model (onderdrukt, maar weer aan te zetten): **magneetlippen** (gaten van 19,5 mm voor magneten met een bodem van 1 mm),
**schroefgaten door het frame** (vierkant van 100 x 100 mm) en de **testverdunningen** uit de testprint met 2 vakken.

![bumper detail](images/bump_detail_v5.png)

## Printen
Gewoon **PLA** is prima. Print plat zoals geëxporteerd, zonder support. Gebruik M4 x 10 schroeven voor de lipjes van 5 mm.

Zie [AGENTS.md](AGENTS.md) voor alle ontwerpdetails, parameters en de werkwijze om het model aan te passen.
