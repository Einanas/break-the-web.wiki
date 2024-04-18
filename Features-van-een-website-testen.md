# Site 1 Hema
##  Performance Test
Als eerst test ik de Performance test Desktop van Hema:
![image](https://github.com/Einanas/break-the-web/assets/144671961/5fe8a62b-37b6-454f-a049-9586a04f723e)

***

De Browser geeft aan bij de Ligthouse test:
* First Contentful Paint is in orde;
* Largest Contentful Paint ook is in orde;
* Total Blocking Time is slecht en dat houdt in dat 870ms veelste lang is en het best onder de 50ms kan blijven voor een goede responsive website;
* Cumulative Layout Shift is in orde;
* Speed Index is matig maar een minimale snelheid om een website te laten opstarten is al goed onder 2 seconde.

***

Ik wil een van de _Opportunities_ en _Diagnostics_ die uit de Performance test is gekomen toelichten en onderzoeken.
De Diagnostic geeft aan dat de website een grote DOM heeft wat ervoor kan zorgen dat de styling langer de tijd nodig heeft om te "calculating" en om de site zelf te laden:
![image](https://github.com/Einanas/break-the-web/assets/144671961/56dfabc4-a467-4f47-a9ed-66ce02c47805)


##  Javascript
Als je de javascript van Hema uitschakelt, krijg je een balk/melding dat je het aan moet zetten om van alle functies te kunnen "profiteren".
![image](https://github.com/Einanas/break-the-web/assets/144671961/db448fb2-1896-4635-b4d6-8adb9b8de28d)
Om dit te kunnen doen doe je het als volgt:
* Je gaat naar Inspecteren
* Ctrl + Shift + P
* javascript intypen


##  muis trackpad
Je kan niet tabben door de website dus het is niet toegankelijk zonder een muis omdat de focus state niet beschikbaar is.

# Site 2 Albert Heijn
## Performance test
Ik heb de Performance van Albert Heijn getest in dit komt er uit: 
![image](https://github.com/Einanas/break-the-web/assets/144671961/17e0a792-ac38-4f66-8b4d-aab2e303f31d)
* First Contentful Paint is op 1.1s en dat is matig;
* Largest Contentful Paint ook is 2.2s en dat is matig;
* Total Blocking Time is slecht en dat houdt in dat 990ms veelste lang is en het best onder de 50ms kan blijven voor een goede responsive website;
* Cumulative Layout Shift is in orde;
* Speed Index is 2.5s en dat is slecht want een snelheid om een website te laten opstarten is al goed onder 2 seconde.

## kleur/kleurblind
Ik heb een aantal kleuren testen gedaan met de instellingen van mijn laptop en ik zie dat bij sommigen de kleine letters zoals de letters die aangeven wat de inhoud van elke product/pakket is wat te klein is en dat bij sommige kleuren de contrast niet veel verschilt:
![image](https://github.com/Einanas/break-the-web/assets/144671961/7ef6d028-4c98-460e-8757-3470db460be9)
![image](https://github.com/Einanas/break-the-web/assets/144671961/10849500-db11-4f99-acf2-3ea45bb0b53b)
![image](https://github.com/Einanas/break-the-web/assets/144671961/4a000512-220c-44f9-a0aa-f628a306e993)
![image](https://github.com/Einanas/break-the-web/assets/144671961/84a38f99-6399-4ded-9287-3c768be5d084)
![image](https://github.com/Einanas/break-the-web/assets/144671961/e7f0c81a-26f0-439b-8ab2-db73847f012e)
![image](https://github.com/Einanas/break-the-web/assets/144671961/e1bb36cc-c9f2-4294-99b7-9ff9cbbdce69)

## content/adblockers


