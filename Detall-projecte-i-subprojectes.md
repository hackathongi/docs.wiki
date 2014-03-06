# Introducció

Nota: aquest document ha set fruït del treball de l'equip organitzador amb voluntat d'estructurar el projecte en micro-reptes que puguin assolir grups reduïts. Òbviament qualsevol nou projecte o idea serà més que benvinguda i tirada endavant després de la formació d'un equip.


**Idea**: Sistema simple i fàcilment integrable per demanar opinions als clients de comerços online (tant de producte físic com no) per tal de demanar opinions als clients d’aquests sites i publicar-les a la web.


**Explicació del projecte**

El fluxe de la plataforma és simple. Tot s’inicia amb una “comanda” en una web d’un usuari de la plataforma, quan aquesta s’ha realitzat s’envien les dades del client que l’ha realitzada i de la comanda en sí al nostre servidor i s’emmagatzemen a la base de dades.
D’aquí, al cap de x dies s’envia un e-mail al client que ha fet la compra i se li demana que valori el servei i aquesta valoració queda emmagatzemada a la nostra base de dades: text explicatiu, estrelles de valoració, etc…
Aquestes opinions es mostren en una pàgina que l’usuari de la plataforma pot vincular fàcilment en la seva web. Si a més es demanen opinions de productes concrets (s’hauria de plantejar aquest mòdul ja que està en el grup d’opcionals) pot mostrar les opions en la fitxa del producte concret


**Objectiu**: Millorar la confiança de futurs compradors ja que podran visualitzar opinions reals i auditades.


**Perquè s’ha escollit aquest projecte**: Es va escollir aquest projecte d’un llistat de més de 10 perquè va semblar que complia amb les següents característiques:

* És un projecte simple d’entendre i pràctic d’explicar
* És un projecte no massa complexe tècnicament realitzable en 24h :)
* Es pot desgranar en petits subprojectes i la integració d’aquests no és massa complexa
* És un projecte que cobreix una necessitat clara que pot ser utilitzat pels assistents o altra gent


**Referents**: Ekomi / Trusted Shops / Confianza online / ...








# Mòduls tècnics

## Móduls principals

**Equip d’integració:** aquest equip serà l’encarregat d’integrar el treball de tota la resta d’equips. És a dir, gestionarà els GITs i anirà mantinguent-se al corrent de les evolucions de cada equip i anar desplegant les últimes versions tant la servidor de desenvolupament com al de producció.

PUNTS CLAU: BBDD, Coordinadors

**Base de dades i API**: Aquest equip serà responsable de mantenir la base de dades, decidir sobre si s’apliquen o no els canvis que requereixin els diferents equips. Ningú podrà modificar el model sense passar prèviament per una reunió amb aquest equip. A més, desenvoluparan una API el més REST possible per tal que els equips que necessiten interactuar amb al base de dades puguin fer-ho.

PUNTS CLAU: BBDD, WebServices

**Módul de prestashop / Magento / Wordpress / etc…** (cada equip en pot ser un de diferent): Desenvolupament de mòduls per les principals plataformes d’e-commerce del mercat per tal que cada vegada que es realitza una comanda aquesta sigui enviada al nostre servidor. Caldrà revisar la documentació de cada plataforma per fer un sistema estandard. En magento, prestashop, shopify, el model és molt clar, però seran més que benvingudes idees d’integració amb wordpress i altres sistemes que de ben segur s’usen per “vendre online” com per exemple, un plug-in per demanar opinió a un client d’una web de lloguer de cases rurals.

PUNTS CLAU: WS i integració amb el mòdul escollit

**Enviament de correus**. Cal programar un procés al servidor perquè passats X dies de que s’ha rebut la comanda s’envií un correu al comprador facilitant-li el link (amb el token de la taula orders) perquè doni la seva opinió. Seria convenient usar un sistema de mailing transaccional tipus mandril o similar.

PUNTS CLAU: Taules Users i Orders, Server, API del servei de mailing


**Pàgina de valoració:** Cal desenvolupar una pàgina en PHP que permeti entrar una valoració estrelles i comentari sobre el servei rebut. El link d’aquesta pàgina és el que enviarà per correu el grup anterior i per vincular la comanda amb la opinió que es crearà s’usarà el Token de la taula Orders

PUNTS CLAU: Taules Orders i Opinions


**Widget** fàcilment integrable via codi HTML: Cal generar un widget en HTML que mostri les opinions. De forma que qualsevol web que hipotèticament contractés el servei pugui integrar-ho fàcilment només posat un codi d’un widget. Aquest widget simplement mostrarà les opinions que s’han rebut i les anirà passant una darrera l’altra. Al clicar al link del widget s’anirà a la pàgina que confeccionarà el grup següent.

PUNTS CLAU: Taules Opinions


**Pàgina on es veuen totes les opinions**: Cal fer una pàgina pública on es mostri la informació d’un client del servei i un llistat de totes les opinions rebudes. De forma que quan un client del client :) piqui al widget s’obri aquesta pàgina i es vegin les opnions de tots els seus clients.

PUNTS CLAU: Taules Users, Clients i Opinions

**Web pública**: treballar amb els equips de negoci i disseny per fer una web on anunciar el servei. Exposar punts forts, què s’ofereix, etc… pot estar completat amb un video explicatiu, formulari de contacte, etc...


## Móduls opcionals

**Pàgina simple per poder contestar** / intercanviar opinions amb els clients que han deixat ressenyes negatives. És a dir, oferir una plataforma de diàleg entre els usuaris del servei i els seus clients per poder-los, per exemple, agraïr la opinió



# Móduls Growth hacking

Discl.: idees per poder llançar el probjecte vinculades amb els equips de negoci. Pràctiques (no sempre honrades) per accelerar l'arrancada.

**Extractor d’opinions** de sistemes similars que ja tenen clients. Actualment hi ha sistemes similars com els esmentats anteriorment. Una idea possible a fi de poder llençar el projecte seria fer un scrapper que “estirés” les opinions que tenen actuals clients d’altres plataformes i enviar-los directament un e-mail amb la seva pàgina ja omplerta amb les opinions que han deixat els seus clients a les webs de serveis similars i oferir-los un preu molt més competitiu. Si els equips de negoci ho veuen una bona idea i hi ha un equip tècnic que vulgui desenvolupar aquesta part pot ser també un mòdul interessant

**Tenir una landing on un usuari o més d'un demanin opinions validades d'un e-commerce.** I en base això, demanar al e-commerce que provi el nostre servei, perquè tenim usuaris que volen saber-ne la opinió. Caldria tenir una landing dinàmica per al màxim número de e-commerce que poguem identificar i una de genèrica per a qualsevol e-commece(que l'usuari l'indiqui). Un cop la web instal·la el servei contestem als usuaris interessats (això es pot deixar com a manual). És interessant tenir un comptador per a saber el nombre de persones que han demanat opinions per un e-commerce.



# Mòduls de Comunicació i disseny
NOTA: la organització i els grups que es facin són totalment lliures però aquí venen unes idees sobre el que es pot fer:
**Disseny de totes les webs** Web pública, widget, pàgina d'opinions de clients, etc...
**Disseny branding, marca, logo**
- Suport en disseny/usabilitat als equips tècnics
- Definició dels continguts del Site
- Optimització SEO dels continguts que generen els plugins dins l’ecommerce
- Optimització SEO del site de Josafat
- Suport al mailing de l’equip de negoci
- Comunicació del servei en general
- Update blog hackatonGi (no en tenim, però es pot fer :D)
- fotos
- videos dels participants donant la seva opinió
- videos dels particpants explicant perquè han vingut
- redacció del contingut minut a minut
- twitter de l’event
- Creació de projecte a Linkedin i comunicació amb els participants
- Anàlisi SEO / SEM de la competència


## Mòduls de negoci
NOTA: la organització i els grups que es facin són totalment lliures però aquí venen unes idees sobre el que es pot fer:

- Naming + USP (unique selling proposition = Slogan)
- Anàlisi de la competència: Ekomi / E Trusted / … Número de clients, número de opinions, facturació
- Preu del servei, opcions de servei,....
- Principals clients de cada servei
- Acords amb que tenen amb altres empreses o institucions
- Definició / escala de serveis
- Redacció de continguts de la web en català, castellà, anglès i francès (blog?)
- Anàlisi de mercat (*equip per país)
- Principals e-commerce Espanya / França / Anglaterra
- Servei d’opinions que utilitzen
- Identificació de clients
- Crear base de dades de possibles clients i possibles institucions
- Redacció de mail de presentació del servei per a client i institucions
- Definir possible oferta a institucions per als seus afiliats. ex: cluster e-commerce Girona, o per empreses de desenvolupament de e-commerce
- Business plan / business planS



**Comercial**: buscar potencials clients pel servei, preparar mailing i comunicació, oferir-los estratègies de migració de serveis actuals (com a través del treball dels grups de growth hacking), etc...

**Legal**

**Comunicació on-line** del projecte, premsa, etc...

