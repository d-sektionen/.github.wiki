<img width="400" alt="Loggan för RumETT" src="https://github.com/user-attachments/assets/d0f52004-fb88-470b-8f06-f196929ec2aa" />

RumETT, sektionsrummet i HusETT (tidigare kallat Config), är ett av D-sektionens sektionsrum. Rummet ligger
på andra våningen av HusETT, bakom A-huset, längst in till höger sett från trappan.

[Hitta till RumETT](https://maps.app.goo.gl/Dn5DyQ6w5pPvr3UM9)

# Låset

Låset till Sektionsrummet i HusETT är ett Assa Ruko Sym (exakt vilken modell är oklart, gissningsvis
[Låshus 565](https://www.assaabloy.com/se/sv/solutions/products/lashus-slutbleck/lashus/modul-och-smalprofil-classic-las-rot/enkla-regellas/lashus-565))
med en iLOQ-cylinder. För att öppas trådlöst används en
[Yale Linus](https://www.yalesmart.com/sg/sgaa-yale-linus) anslutningsenhet med tillhörande
[Yale Connect Wifi Bridge](https://www.yalehome.com/sg/en/products/accessories/yale-connect-wi-fi-bridge)
som kontrolleras via en Home Assistant-instans som körs på [[Nya D-sektionen-servern]].

### Home Assistant

Tidigare användes biblioteket [yalexs](https://github.com/Yale-Libs/yalexs) för att kontrollera
låset, men efter att Yale Access införts och August-APIt deprecatats sent 2023 slutade denna lösning
att fungera. Den temporära fixen som då introducerades var att använda Yales Home Assistant plugin
via en Home Assistant instans som körs på vår server. I framtiden bör en undersökningsgrupp inom
WebbU tillsättas för att framställa en bättre lösning.

**Möjliga lösningar som tidigare lyfts**

- Byte av låshylsa till en med stöd för elektronisk upplåsning, lik
  [den LiTHe Blås använder](https://www.assaabloy.com/se/sv/solutions/products/elektrisk-lasning/eltryckeslas/abloy).
- Reverse-engineering av det nya Yale-access APIt. Eftersom vår lösning endast behöver fungera
  lokalt behöver vi ingen fungerande oauth-redirect, vi kan använda Yales redirect och helt enkelt
  avläsa token från 301-responsen.
