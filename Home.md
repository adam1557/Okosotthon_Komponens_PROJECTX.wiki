# **Ha szükséges az eszköz konfigurálása, kézi lépések**
(SSH is lehetséges Windows távoli asztallal, felhasználónév:root, jelszó:projektmunka2)
1. Csatlakoztassa a készülékhez a Mini HDMI to HDMI átalakítót.
2. Kösse össze Raspberry pi-t és a tetszőleges kimeneti eszközt HDMI kábellel.
3. Csatlakoztassa a készülékhez az USB Hubot.
4. A táp segítségével csatlakoztassa a Raspberry Pi-t az áramforráshoz.
5. Az eszköz autómatikusan bekapcsol, és végigmegy a boot folyamaton, amely után azonnal konfigurálható.

**A lépések betartása rendkívül fontos, ugyanis a Raspberry Pi Zero W nem fog képet adni, amennyiben az áramforráshoz való csatlakozás után csatlakoztatjuk a HDMI kábelt.**

# **Csatlakozás a hálózathoz**
Mivel a Raspberry Pi Zero W képes vezeték nélküli (WIFI) kapcsolatra kiegészítő modulok nélkül, így a jobb felső sarokban található WIFI ikonra kattintva, válasszuk ki a hálózatot amihez csatlakozni szeretnénk, valamint adjuk meg annak jelszavát, amennyiben jelszóval védett.

# **Első indítás, beüzemelés**
Vigyük a Raspberryt arra a helyre ahol szeretnénk  elhelyezni csengőnket, adjunk neki tápellátást. Amennyiben a mikrokontroller eléri a hálózatot, 5 percen belül a rendszer éles lesz és használatra kész..

# **Végrehajtás**
A rendszeren futó folyamatok teljesen automatizáltak.

Amint egy vendég csenget a gomb megnyomásával, egy hang fog lejátszódni, esetünkben két csengés után: "Üdvözöljük kedves vendégünk, értesítettük Boldizsárt csengetéséről, kérjük várjon türelemmel". Ekkor a tulajdonos kapni fog egy emailt, hogy csengetnek. Az alkalmazás megnyitásával és bejelentkezéssel válaszolhat, de el is utasíthatja a csengetést. Amennyiben válaszol, úgy látni fogja a Raspberry kameraképét minimálisan elhanyagolható késleltetéssel.