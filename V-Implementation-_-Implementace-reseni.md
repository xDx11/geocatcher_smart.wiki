# IMPLEMENTATION / IMPLEMENTACE ŘEŠENÍ

Aplikace je vyvíjena pro platformu Android ve vývojovém prostředí Android Studio z důvodu světové rozšířenosti tohoto operačního systému. Aplikace pro platformu Android jsou navíc programovány v objektově orientovaném jazyku Java. Cílovou verzí aplikace je android verze 6.0 API 24 ale pro zachování zpětné kompatibility je minimální verze Androidu 4.1 API 16.
Aplikace je strukturována a rozdělena do komponent, kdy každá komponenta obsahuje pouze svoji funkcionalitu. Rozdělení do komponent zrcadlí spouštěcí aktivita aplikace MainActivity, která plní funkci rozcestníku k jednotlivým komponentám. Aplikace tedy obsahuje komponenty Mapa, Keše, Kompas, Baterka, Import a Point-to-Point navigaci. <br /><br />
Obecně lze všechny třídy aplikace rozdělit na část modelovou obsahující třídy popisující reálné objekty, část pohledovou obsahující aktivity a část business logiky obsahující aplikační kód.<br /><br />
Základní a nejdůležitější třídou v modelové neboli doménové části aplikace je třída Cache. Třída Cache je objekt reprezentující geokeše neboli poklady. Na třídu Cache jsou dále navázány třídy Log_Cache a Waypoint. Třída Log_Cache reprezentuje záznam obsahující informace o daném nálezu od konkrétního uživatele. Logy, resp. záznamy o hledání se importují spolu s geokeší a aplikace zobrazuje maximálně pět posledních záznamů. Třída Waypoint reprezentuje trasový bod. Geokeše se rozdělují dle specifických typů a některé typy geokeší se mohou skládat z více trasových bodů, které je potřeba navštívit a splnit určitý úkol na daném místě. Poslední doménovou třídou je třída ImportObject sloužící jako pomocný objekt při importu geokeší obsahující seznamy geokeší a trasových bodů. <br /><br />
Business logika obsahuje třídy Caches_DB implementující práci s databází SQLite, GPXparser, LOCparser a JSONparser obsahující logiku pro přístup, čtení a zpracování daných souborů dle názvu třídy. GPXparser a LOCparser slouží k zpracování a importu geokeší. Import geokeší do databáze aplikace je implementován pomocí souborů typu GPX a LOC, kdy se jedná o mezinárodní standardizované formáty pro ukládání polohy definované o uživatelské tagy pro reprezentaci geokeší, přiložených logů i trasových bodů. Soubory GPX i LOC jsou vlastně XML soubory a jsou i tak parsovány. V projektu jsou XML soubory parsovány pomocí přístupu DOM (Document Object Model). Problém algoritmu importu je v importu trasových bodů a jejich párování s konkrétní geokeší ke které patří. Některé nástroje totiž generují trasové body do jednoho souboru nebo odděleně do dvou souborů. Dalším problémem je nemožnost identifikace skupiny trasových bodů k dané geokeši, lze pouze zjistit příslušnost trasových bodů mezi sebou. Proto je import rozšířen o další metody detekce automatického párování v případě, že počet geokeší odpovídá počtu skupin trasových bodů. <br /><br />
V neposlední řadě do aplikační logiky patří i třída Utils s pomocnými statickými metodami jako je např. metoda CalculationByDistance (LatLng StartP, LatLng EndP) vypočítávající vzdálenost mezi dvěma souřadnicemi pomocí Haversinovi formule pro výpočet vzdáleností. <br /><br />
Pohledová část se skládá z velkého množství aktivit a není potřeba popisovat veškeré aktivity. Aktivitu lze jednoduše popsat jako jednu obrazovku, která se zobrazuje uživateli.  <br /><br />
Stěžejní aktivitou aplikace je MapsActivity (obrázek 3) zobrazující uživateli mapu prostřednictvím Google Maps API v2. Do mapy jsou následně načteny ukazatele geokeší dle jejich polohy a filtru zvoleného dle uživatele (druh geokeše, seznam keší). Ukazatele geokeší jsou graficky znázorněny dle jejich typu i stavu (nalezeno/nenalezeno). Při kliknutí na ukazatel se aktivuje geofence o velikosti průměru dle nastavení uživatele. Při kliknutí na ukazatel si lze nechat zobrazit detaily geokeše, nebo přepnout do aplikaci do módu Point-to-Point radar, resp. přejít do PointToPointActivity (obrázek 5). Veškeré nastavení uživatele se ukládá mezi data aplikace pomocí SharedPreference API umožňující ukládání Key-Value dat. Důležitým prvkem MapsActivity je plánování trasy popsaný v předešlé kapitole. <br /><br />
<p align="center">
<img src="http://img20.rajce.idnes.cz/d2001/14/14022/14022602_a002a352a8d2ce3a7fc8d63dfe3d27aa/images/geo_03.jpg?ver=0" width="304" height="541"/>
</p>

Obrázek 3 - MapsActivity s praktickým zobrazením smart algoritmu pro plánování trasy

K dalším stěžejním aktivitám patří MainCachesActivity (obrázek 5) zobrazující seznam geokeší načtených z databáze SQLite. Každá položka seznamu zobrazuje název geokeše, její souřadnice, typ, stav a vypočítanou vzdálenost od uživatelovi lokace. Geokeše lze samozřejmě filtrovat, řadit i v nich vyhledávat. Geokeše lze i manuálně udržovat, proto jsou implementovány aktivity umožňující Create, Read, Update, Delete operace. Na obrázku 4 je znázorněna DetailCacheActivity, která zobrazuje detailní popis geokeše i s logy. <br /><br />

<p align="center">
<img src="http://img20.rajce.idnes.cz/d2001/14/14022/14022602_a002a352a8d2ce3a7fc8d63dfe3d27aa/images/geo_05.jpg?ver=0" width="304" height="541"/>
</p>

Obrázek 4 - DetailCacheActivity

PointToPointActivity (Obrázek 5) je implementována následujícím způsobem. Jde o rozšíření funkcionality obyčejného kompasu z CompassActivity. Postup algoritmu pro point-to-point radar: <br /><br />
1.	Pomocí dat ze senzorů magnetometru a akcelometru se zjistí azimut = princip kompasu
2.	Zjistí se uživatelova pozice pomocí Google Play Services
3.	Zavolá se metoda sleduj s parametrem cílové lokace
4.	Odhadne se magnetické pole v bodě současné pozice
5.	Zjistí se odchylka azimutu současné a cílové pozice
6.	Vypočítání směru natočení ukazele pomocí odečtění odchylky azimutu z kroku 5 od azimutu z kroku 1

<p align="center">
<img src="http://img20.rajce.idnes.cz/d2001/14/14022/14022602_a002a352a8d2ce3a7fc8d63dfe3d27aa/images/geo_04.jpg?ver=0" width="304" height="541"/>
</p>

Obrázek 5 - MainCachesActivity

<p align="center">
<img src="http://img20.rajce.idnes.cz/d2001/14/14022/14022602_a002a352a8d2ce3a7fc8d63dfe3d27aa/images/geo_06.jpg?ver=0" width="304" height="541"/>
</p>


