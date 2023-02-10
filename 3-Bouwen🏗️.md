Ik ben begonnen door mijn oude visite kaartje te importeren (als code). Ik heb gekeken hoe ik hem anders wilde en hoe ik dat ga doen. Ik heb meerdere keren naar mijn project bord gekeken om goed oog te houden op wat ik wilde doen in het visite kaartje. Ik heb veel nieuwe technieken geleerd die ik heb toegepast vanaf het oude kaartje. Je kan goed vergelijken hoeveel ze veranderd zijn. <br><br> Bekijk ze hier <br>oud:https://sascha-davidson.github.io/your-tribe-profile-card/ <br>nieuwe:https://zany-gray-pronghorn-kilt.cyclic.app/

Het eerste dat mij handig leek was door het kaartje te laten groeien vanuit het middelpunt van mijn website. Dit is iets dat ik nu nieuw gebruik vanaf de afgelopen twee projecten. Dat is met `absolute en transfrom/tranlate`. Dit heb ik geleerd bij de we♥web van de meneer van We Transver hoe hij een ogen op een banaan heeft gezet. Nu als mijn website de max screen height bereikt blijft het mooi gecentreerd staan.

Ik laat nu meer informatie zien op mijn visite kaartje waardoor mijn design niet kloppend is. Mijn oplossing voor dit probleem is om de div te een `overflow: scroll;` te geven. Hierdoor kan ik meer content kwijt in het zelfde design. Dit is handig omdat ik mijn content in de api heb gezet en als ik deze aanpas pas het automatisch in het design.

Door dat ik hierboven overflow scroll heb gedaan heb ik een niet meer zo mooie scrollbar. Ik heb daarom besloten om deze custom mooier te maken, dit heb ik al een keer eerder gedaan maar het is niet makkelijk. Ik vond het niet mooi dat de scroll bar tegen de zijkant van de div en de top/bottom aan staat. Ik heb uitzitten vogelen hoe ik dit anders kan maken (Dit is niet makkelijk). Ik heb de `thumb` een border gegeven zodat er rechts wit ruimte komt, daardoor moest de width van de scrollbar erg breed worden. Om te zorgen dat de rest van mijn kaartje niet veel naar links word gegooid heb ik op de kaar een calculatie gemaakt van zijn eigen breedte - de breedte van de scrollbar zodat de content gecenterd blijft. De hoogte van de scrollbar is op de zelfde manier gedaan een calculatie van de zelfde padding van de div - .5rem om de zelfde hoogte te krijgen zoals de content van het kaartje.

![image](https://user-images.githubusercontent.com/112861160/218072292-6fa3bdca-a0b1-4f57-af44-f7775e9ff023.png)

Veel content heb ik vervangen voor de gegeven uit de api. Ik heb een voorbeeld na gemaakt om het werkend te krijgen, Ik vind het nog te nieuwe om het te begrijpen. Ik zie wel de voordelen van een api en node. node om bijvoorbeeld 1 footer te maken en die dan in te laden in alle pagina's of een api om de eigenaar van een webshop zijn eigen webshop te kunnen onderhouden. Dit is heel handig en ik wil hier meer in leren en beter in worden.

## voor de toegankelijkheid
### tab
Tab werkte op de achtergrond maar daar heb je niet aan als het niet ziet. Ik heb online een oplossing gevonden hoe ik het kaartje automatisch laat omdraaien als je een tab element op de achterkant heb. Dat is door het gebruik van `focus-within`, hierdoor werkt mijn kaartje ook met keyboard.

### mobile
Mijn website werk rondom een `hover`, dit werkt niet op telefoon. Om dit probleem op te lozen leek het mij handig om voor de mobile de `hover` te vervangen voor een `onklick toggle`. Ik heb een video gevonden die vertelt hoe je het verschil kan maken tussen de hover en none hover aparaten. hierdoor kan ik mijn styling voor hover op apparaten zeten die het hebben en een andere manier voor apparaten die het niet hebben. Het leek mij handig om een `onklick toggle` te gebruiken. Dan kan het het aan en uit klicken, maar dat werkte niet. Het werkte wel als ik het testen op mijn computer maar op mijn telefoon werkte het niet. zo heb ik het idee niet gebruikt en toch een hover gebruikt.

![image](https://user-images.githubusercontent.com/112861160/218086386-a1a538ac-e787-407b-bc09-a29e92b41459.png)

![image](https://user-images.githubusercontent.com/112861160/218086275-7b14fde0-fbd5-4149-aee0-f48793ee1ad1.png)