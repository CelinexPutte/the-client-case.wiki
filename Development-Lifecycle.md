# Analyseren
We hebben uitleg gekregen over de opdracht. Helaas was de opdrachtgever zelf op vakantie, dus het was niet ideaal. Als groepje hebben we een debriefing geschreven en onze vragen op de mail gezet. De opdrachtgever was erg tevreden over de debriefing en heeft onze vragen beantwoord.

Vervolgens heb ik naar hun website gekeken. Ik heb mij vooral gefocust op de lay-out, kleuren en lettertype.

# Ontwerpen
Ik ben begonnen met verschillende ideeën uit te werken:

<img src="https://user-images.githubusercontent.com/112859814/193220899-55a90875-a358-47f4-87e5-c4b60d109360.jpg" alt="Schets 1 en 2" width=25% />

<img src="https://user-images.githubusercontent.com/112859814/193220904-29f98c24-d9ac-4a7c-a35e-0867ae387556.jpg" alt="Schets 3, 4 en 5" width=25% />

<img src="https://user-images.githubusercontent.com/112859814/193220908-1a0c5a30-4492-4ba6-92b7-9d188a55673e.jpg" alt="Schets 6 en 7" width=25% />

Dit zijn de definitieve schetsen geworden:

![20220930_095213](https://user-images.githubusercontent.com/112859814/193221117-29453fe7-f711-48ff-8503-32f5b00b4c6d.jpg)
![20220930_095251](https://user-images.githubusercontent.com/112859814/193221128-2f5b4f96-cbb5-47cf-83fa-507a472202ff.jpg)

Dit is de breakdownschets:
![20220930_101238](https://user-images.githubusercontent.com/112859814/193224675-c6bd0f0c-463d-4b6b-a8b7-ae66746cdea7.jpg)
![20220930_101303](https://user-images.githubusercontent.com/112859814/193224684-57e0cf44-36e1-4527-a88d-0fea158384f7.jpg)


# Bouwen

Ik ben begonnen met de opzet van de pagina te maken. Ik heb een `header`, `main` en `footer` gemaakt. Een `nav` was niet nodig omdat deze in de `header` staat. 

Eerst heb ik de `header` ingedeeld. Linksboven heb ik het logo geplaatst en aan de rechterkant het menu. Ik heb nog niet eerder gewerkt met een functie dat je van klik naar scroll gaat. Dit heb ik opgezocht op internet. Uiteindelijk is het gelukt. Daarna heb ik de styling gedaan.

De steden heb ik opgedeeld in `article` delen. Ik heb met `:even` en `:odd` de kleuren om-en-om gestyled en `grid` voor de positionering gebruikt. De titel is gemaakt en de adressen zijn toegevoegd. Eerst wilde ik een live Google Maps kaart toevoegen per stad, maar dit was voor mij op dit moment te moeilijk. Uiteindelijk heb ik ervoor gekozen om screenshots te maken van een kaart met locatiepins er op. Het is altijd mogelijk om later nog wel een live kaart toe te voegen.

Voor de `footer` heb ik het design van hun eigen website aangehouden. Zelf heb ik nog knoppen toegevoegd die verwijzen naar hun eigen site en het contactformulier. Ik heb hierin gewerkt met `grid`. Op deze manier kon ik het zinnetje helemaal onderaan in het midden positioneren.

Als laatste heb ik een `@media` geschreven zodat de pagina op mobiele versie ook goed werkte. De navigatiebalk is vervangen door een hamburgermenu. Voor nu werkt deze nog niet, omdat ik te weinig kennis van JavaScript daarvoor heb. Ook staat alle informatie per stad nu onder elkaar in plaats van naast elkaar.

# Integreren

Voor nu blijft de site op mijn GitHub omgeving staan. Mocht de opdrachtgever mijn site echt willen gebruiken, moet dat geïntegreerd worden op hun eigen pagina. Dan zullen er ook een aantal onderdelen aangepast moeten worden, zoals de navigatie (het is nu gemaakt als losse website).

Ik heb issues gemaakt voor dingen waar ik nog aan kan werken later. Voorbeelden hiervan zijn een live kaart, het hamburgermenu en verduidelijking van de pagina.

# Testen

Tijdens het testen ben ik er achter gekomen dat mijn site redelijk responsive is. Tot 750px gaat alles goed. Daarna is de pagina eigenlijk te breed voor het scherm. Hiervoor ga ik een mediaquery schrijven. Dit is uiteindelijk gelukt en de website werkt goed.