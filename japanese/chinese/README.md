# Page

## FAQ

<table data-view="cards"><thead><tr><th></th><th data-hidden data-card-cover data-type="image">Cover image</th></tr></thead><tbody><tr><td></td><td><a href=".gitbook/assets/CleanShot 2025-10-24 at 10.49.52.gif">CleanShot 2025-10-24 at 10.49.52.gif</a></td></tr></tbody></table>

### Varför behöver vi OlympusDAO överhuvudtaget? <a href="#varfoer-behoever-vi-olympusdao-oeverhuvudtaget" id="varfoer-behoever-vi-olympusdao-oeverhuvudtaget"></a>

Stabila mynt med dollarpengar har blivit en viktig del av krypto på grund av deras bristande volatilitet jämfört med tokens som Bitcoin och Ether. Användarna är bekväma med att genomföra transaktioner med stabila mynt i vetskap om att de har samma köpkraft idag jämfört med imorgon. Men detta är en villfarelse. Dollarn kontrolleras av den amerikanska regeringen och Federal Reserve. Detta innebär att en depreciering av dollarn också innebär en depreciering av dessa stabila mynt.OlympusDAO vill lösa detta genom att skapa en fritt flytande reservvaluta, OHM, som backas upp av en korg av tillgångar. Genom att fokusera på utbudstillväxt snarare än prisökning hoppas OlympusDAO att OHM kan fungera som en valuta som kan behålla sin köpkraft oberoende av marknadens volatilitet.

### Är OHM ett stabilt mynt? <a href="#aer-ohm-ett-stabilt-mynt" id="aer-ohm-ett-stabilt-mynt"></a>

Nej, OHM är inte ett stabilt mynt. OHM strävar snarare efter att bli en algoritmisk reservvaluta som backas upp av andra decentraliserade tillgångar. I likhet med idén om guldstandarden ger OHM ett fritt flytande värde som dess användare alltid kan falla tillbaka på, helt enkelt på grund av de fraktionella statskassareserverna som OHM hämtar sitt inneboende värde från.

### OHM är backed, inte pegged. <a href="#ohm-aer-backed-inte-pegged." id="ohm-aer-backed-inte-pegged."></a>

Varje OHM har ett DAI som stöd, inte är knutet till det. Eftersom statskassan täcker varje OHM med minst 1 DAI, skulle protokollet köpa tillbaka och bränna OHM när de handlas under 1 DAI. Detta leder till att OHM-priset återigen stiger till 1 DAI. OHM skulle alltid kunna handlas över 1 DAI eftersom det inte finns någon övre gräns som protokollet har fastställt. Tänk pegged == 1, medan backed >= 1.Man kan säga att OHM:s golvpris eller inneboende värde är 1 DAI. Vi anser att det faktiska priset alltid kommer att vara 1 DAI + premie, men i slutändan är det upp till marknaden att avgöra det.

### Hur fungerar det? <a href="#hur-fungerar-det" id="hur-fungerar-det"></a>

På en övergripande nivå består OlympusDAO av en protokollförvaltad kassa, protokollägd likviditet ([POL](https://app.gitbook.com/o/-MYfkWbCEr4-AnVvIx6p/s/xXc08IdF2FZziIcHR0Ob/referenser/glossary#pol)), en obligationsmekanism och belöningar som är utformade för att kontrollera utbudsexpansionen.Obligationsförsäljningen genererar vinst för protokollet, och statskassan använder vinsten för att prägla OHM och distribuera dem till stakers. Med likviditetsobligationer kan protokollet ackumulera sin egen [likviditet.](https://app.gitbook.com/o/-MYfkWbCEr4-AnVvIx6p/s/xXc08IdF2FZziIcHR0Ob/referenser/glossary#liquidity-bonds) Läs inlägget nedan om [betydelsen av POL](https://app.gitbook.com/o/-MYfkWbCEr4-AnVvIx6p/s/xXc08IdF2FZziIcHR0Ob/grunderna/basics#varfoer-behoever-vi-olympusdao-oeverhuvudtaget).

### Vad kommer OHM:s inneboende värde att vara i framtiden? <a href="#vad-kommer-ohm-s-inneboende-vaerde-att-vara-i-framtiden" id="vad-kommer-ohm-s-inneboende-vaerde-att-vara-i-framtiden"></a>

Det finns inget entydigt svar på detta, men det inneboende värdet kan bestämmas av resultatet av finansförvaltningen. Om t.ex. kassan kan garantera att varje OHM backas upp med 100 DAI, kommer det inneboende värdet att vara 100 DAI. Det kan också bestämmas av DAO. Om DAO till exempel beslutar att höja prisgolvet för [OHM komme](https://forum.olympusdao.finance/d/31-use-price-floor-as-tool-for-monetary-policy)r dess inneboende värde att öka i motsvarande grad.

### Hur lyckas protokollet upprätthålla den höga APY för insatserna? <a href="#hur-lyckas-protokollet-uppraetthalla-den-hoega-apy-foer-insatserna" id="hur-lyckas-protokollet-uppraetthalla-den-hoega-apy-foer-insatserna"></a>

Låt oss säga att protokollet siktar på en årlig avkastning på 1 000-10 000 % (se [OIP-18 ](https://forum.olympusdao.finance/d/77-oip-18-reward-rate-framework-and-reduction)för mer information), vilket skulle innebära en minsta avkastning på cirka 0,2105 %, eller en daglig tillväxt på cirka 0,6328 %. Se ekvationen ovan för att lära dig hur [APY beräknas från belöningsavkastningen](https://app.gitbook.com/o/-MYfkWbCEr4-AnVvIx6p/s/xXc08IdF2FZziIcHR0Ob/grunderna/basics#varfoer-behoever-vi-olympusdao-oeverhuvudtaget).Om det finns 100 000 OHM som är staked just nu, skulle protokollet behöva mynta ytterligare 632,8 OHM för att uppnå denna dagliga tillväxt. Detta är möjligt om protokollet kan få in minst 632,80 dollar i dagliga intäkter från obligationsförsäljning. Även om protokollet inte inbringar så mycket intäkter kan det fortfarande upprätthålla 1 000 % APY under en avsevärd tid ([se till exempel bankkortet](https://dune.xyz/queries/102766/207436)) på grund av överskottsreserven i statskassan.

### Måste jag ta bort min insats och satsa OHM på varje epok för att få mina rebase-belöningar? <a href="#maste-jag-ta-bort-min-insats-och-satsa-ohm-pa-varje-epok-foer-att-fa-mina-rebase-beloeningar" id="maste-jag-ta-bort-min-insats-och-satsa-ohm-pa-varje-epok-foer-att-fa-mina-rebase-beloeningar"></a>

Nej, när du väl har fastställt OHM med OlympusDAO kommer din fastställda OHM-balans att automatiskt sammansättas vid varje epok. Den ökningen av saldot utgör dina rebase-belöningar.

### Hur följer jag mina rebase-belöningar? <a href="#hur-foeljer-jag-mina-rebase-beloeningar" id="hur-foeljer-jag-mina-rebase-beloeningar"></a>

Du kan följa dina rebase-belöningar genom att beräkna ökningen av ditt satsade OHM-saldo.

1. 1.Notera värdet för aktuellt index på insatssidan när du [sätter](https://app.gitbook.com/o/-MYfkWbCEr4-AnVvIx6p/s/xXc08IdF2FZziIcHR0Ob/grunderna/basics#varfoer-behoever-vi-olympusdao-oeverhuvudtaget) in ditt OHM för första gången. Vi kallar detta för startindex.

![](https://files.gitbook.com/v0/b/gitbook-legacy-files/o/assets%2F-MV4hwONledQK5nEDaUc%2F-Mi6wHAFdphGzOpk0i6e%2F-Mi6x6sOKRCJcnNPxDwF%2Findex_old.png?alt=media\&token=ab644cc3-ac61-4774-b559-12346619d1c6)

1. 1.Om du vill veta hur mycket ditt saldo har ökat efter att du har satsat en tid, kontrollera värdet för aktuellt index igen. Vi kallar detta för slutindex.
