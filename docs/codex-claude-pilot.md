# Dev Híd: Claude Code és Codex közös fejlesztés

A meglévő Claude Code koordinátor marad a beszélgetés és a feladatkiosztás gazdája. A Dev Híd egy külön Codex ágens. A két ágens a Marveen belső üzenetein és ugyanazon Kanban-feladat részfeladatain keresztül adja át a munkát. A Codex ágensnek nem kell saját Telegram-, Slack- vagy más chatcsatorna. Ez Codex munkamenet, nem egy tetszőleges meglévő ChatGPT beszélgetés szinkronizálása.

## Egy példány beállítása

1. Ellenőrizd, hogy a futó Marveen build támogatja a Codex motort és a relay profilt, és a dashboardot futtató felhasználó eléri a Codex CLI-t. A jelenlegi launcher a relay profilhoz legalább a 0.163.0-s Codexet kéri. Kövesd a futó build követelményeit.
2. A [minta](../config-examples/dev-hid.example.json) alapján hozz létre egy helyi, csatorna nélküli ágenst a tulajdonosi dashboardon vagy annak támogatott ágens-létrehozó API-ján. A mintában szereplő abszolút konfigurációs útvonal csak példa: a tényleges, dedikált Codex home az ágens munkakönyvtárán kívül legyen. A bejelentkezést a tulajdonos végezze a szerveren; kulcs, token és bejelentkezési kód ne kerüljön a kártyára.
3. Hagyd a Codexet relay módban. A Codex csak a kijelölt munkakönyvtárban dolgozzon. A koordinátor vagy az operátor készítsen külön checkoutot a feladathoz, és gondoskodjon a szükséges bemenetekről és függőségekről. Ha valami hiányzik a futtatáshoz, a Codex jelezze blokkolóként; ezért ne kapjon teljes gép- vagy hálózati hozzáférést.
4. Indítsd a Dev Hidat, majd a meglévő Claude koordinátortól küldj próbaüzenetet. Csak akkor tekintsd működőnek a kapcsolatot, ha a Codex megkapta, és a koordinátor tényleges visszajelzést kapott.

## Feladatátadás

- A koordinátor a közös kártyán rögzíti a célt, kiinduló commitot, a szerkeszthető fájlokat, a tesztet és az átadható adatok körét. Párhuzamos munkánál két külön részfeladat, külön munkakönyvtár és külön Git-ág kell. Ugyanazt a fájlt ne szerkessze egyszerre mindkét ágens.
- A Codex és a Claude Code is kódot írhat és tesztelhet a saját részfeladatán. Második körben cserélhetik a szerzői és ellenőrző szerepet. Az átadás a kártyán tartalmazza a commitot vagy diffet, a megváltozott fájlokat, az ellenőrzés parancsát és eredményét, valamint azt, ami kimaradt.
- A koordinátor ellenőrzi a két eredményt együtt. Ne küldj ügyféladatot, titkot vagy teljes naplót a másik szolgáltatónak. Éles adatbázishoz, kiadáshoz, automatikus összeolvasztáshoz vagy telepítéshez a pilot nem ad engedélyt.

## Próba

Teszt-repóban vagy külön teszt-checkoutban a Claude készítsen egy kis dokumentációs változtatást, a Codex pedig egy független, ártalmatlan tesztet. Mindkettő hagyjon külön diffet vagy commitot és teszteredményt. Ellenőrizd a kártyán a két átadást és a koordinátor visszajelzését. Azt is próbáld ki, hogy ha a Codex leáll, a feladat nem lesz tévesen kész. A pilot visszavonása: állítsd le az új ágenst, vedd le róla a tesztkártyákat, és ne változtass a meglévő Claude ágensen.
