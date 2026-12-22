# vibeCAD

Proiectează mobilier în AutoCAD prin Claude Code. Descrii piesa în cuvinte, iar vibeCAD construiește solidele 3D, face planșele 2D (vederi, secțiuni, detalii, cote, indicator, tabel de componență) și le verifică pe reguli de desen.

## Ce trebuie
- Windows 10 sau 11, pe 64 de biți
- AutoCAD 2026 (nu LT), deschis
- Claude Code
- opțional, FreeCAD 1.1, pentru exportul STEP

## Instalare
1. Descarcă arhiva din [Releases](../../releases) și dezarhiveaz-o într-un folder al tău.
2. Deschide folderul în Claude Code și aprobă serverul `vibecad`.
3. Scrie, de exemplu: `/vibeCAD noptieră 450 × 400 × 550 din PAL de 18, cu un sertar`.

Programul nu e semnat digital, deci Windows poate afișa un avertisment la prima pornire.

## Setări
În `setari.json` schimbi numele din indicator, codul și fontul. Cu `"cod": "-"` codurile rămân „-”; cu `"cod": "auto"` se numerotează singure.

## Limite
- Regulile sunt orientative. Planșele nu sunt garantate conforme cu un standard și trebuie verificate de un om înainte de fabricație.
- Feroneria e desenată simplificat. Găurile se iau din fișa tehnică a produsului cumpărat.
- Nu face piese înclinate în două plane, forme strunjite sau fronturi desenate deschise.

AutoCAD este marcă înregistrată a Autodesk, iar Claude aparține Anthropic. Proiectul nu are legătură cu aceste companii.

## Drepturi
© 2026 fatalitsu. Toate drepturile rezervate.

Programul poate fi descărcat și folosit gratuit. Nu este permisă redistribuirea, modificarea sau vânzarea lui fără acordul autorului. Este oferit ca atare, fără garanții.

Bibliotecile incluse își păstrează licențele, livrate în arhivă.
