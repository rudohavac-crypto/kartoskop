# Kartoskop – iOS appka (zadarmo, mimo App Store)

Appka je tá istá ako webová verzia (priečinok `www/`), zabalená do natívnej iOS aplikácie
(Capacitor 9, WKWebView). Navyše má systémové oznámenia, haptiku a zdieľanie súborov.
Vyžaduje iOS 15 alebo novší.

## Cesta A – máš Mac (najjednoduchšie)
1. Nainštaluj Xcode 26 (App Store, zadarmo) a Node.js 22 (nodejs.org).
2. V Termináli v tomto priečinku:
       npm install
       npx cap sync ios
       open ios/App/App.xcodeproj
3. Xcode → vľavo App → Signing & Capabilities → Team: pridaj svoje bežné Apple ID
   (Add an Account…) a zmeň Bundle Identifier na vlastný, napr. sk.rudi.kartoskop.
4. Pripoj iPhone káblom, zapni Nastavenia → Súkromie a bezpečnosť → Režim pre vývojárov,
   vyber iPhone hore v Xcode a stlač ▶. Prvýkrát: Nastavenia → Všeobecné → VPN a správa
   zariadenia → dôveruj svojmu Apple ID.
Zadarmo podpísaná appka platí 7 dní. Potom ju znova spustíš z Xcode (údaje v appke ostanú).

## Cesta B – bez Xcode: hotový .ipa z GitHubu + AltStore
1. Na github.com si vytvor bezplatný účet a nový repozitár. Nahraj doň celý obsah tohto priečinka
   (bez `node_modules`).
2. Záložka Actions → „Zostaviť iOS appku“ → Run workflow. Po 5 až 10 minútach stiahneš
   artefakt `Kartoskop-ipa` (v ňom je Kartoskop.ipa). Verejný repozitár je na to zadarmo.
3. Nainštaluj AltStore (altstore.io) alebo SideStore, alebo Sideloadly (sideloadly.io),
   prihlás sa bežným Apple ID a nahraj Kartoskop.ipa do iPhonu. Appka sa podpíše tvojím Apple ID.
   AltStore ju obnovuje sám každý týždeň, keď je iPhone na rovnakej Wi-Fi ako počítač s AltServerom.

## Po zmene webovej časti
Skopíruj nový `index.html` do `www/` a spusti `npx cap sync ios`, potom znova zostav (A alebo B).

## Poznámky
* Zadarmo podpísaná appka: platnosť 7 dní, najviac 3 appky naraz na jednom zariadení.
  Trvalý podpis (rok) a TestFlight vyžadujú platené Apple Developer Program (99 USD ročne).
* Odkazy na výmenu v natívnej appke potrebujú adresu webovej verzie: Viac → Výmena → Adresa webovej verzie.
* Rozpoznávanie textu (Tesseract) a ceny sa sťahujú z internetu, bez pripojenia nefungujú.
