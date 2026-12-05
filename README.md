<!-- header:start -->
<h1 align="center">OpenPFD</h1>

<p align="center">
  <a href="https://redzikowski.com/portfolio/openpfd"><img src="docs/readme/icon.png" alt="OpenPFD" width="128" height="128"></a>
</p>

<p align="center">
  <strong>Primary Flight Display z Airbusa, Boeinga albo G1000 zasilany prawdziwymi danymi z czujników i GPS telefonu.</strong><br>
  <em>An Airbus, Boeing or G1000 primary flight display driven by real data from the phone’s sensors and GPS.</em>
</p>

<p align="center">
  <a href="https://redzikowski.com/portfolio/openpfd"><img alt="download" src="https://img.shields.io/github/v/release/BlackSingularities/OpenPFD?label=download&color=fe7d37&filter=v*"></a>
  <a href="https://buycoffee.to/adamredzikowski"><img alt="support buycoffee.to" src="https://img.shields.io/badge/support-buycoffee.to-ff5f5f"></a>
  <a href="https://paypal.me/AdamRedzikowski"><img alt="support PayPal" src="https://img.shields.io/badge/support-PayPal-0070ba"></a>
  <img alt="Android 8+" src="https://img.shields.io/badge/Android-8%2B-34A853">
</p>

<p align="center">
  <img src="docs/readme/screenshot-1.webp" alt="PFD w stylu Airbusa z taśmami prędkości i wysokości" width="260">
  <img src="docs/readme/screenshot-2.webp" alt="OpenPFD – Garmin G1000 (Android)" width="260">
  <img src="docs/readme/screenshot-3.webp" alt="OpenPFD – Boeing 787 (Android)" width="260">
</p>
<!-- header:end -->

Aplikacja na Androida wyświetlająca realistyczny **Primary Flight Display** (Airbus A320, Boeing 737, Garmin G1000 SVT) oraz analogowy panel **Cessny 172** na pełnym ekranie zasilany **prawdziwymi danymi** z czujników telefonu i GPS.

| Parametr | Źródło |
|---|---|
| Pochylenie / przechylenie | wektor rotacji (żyroskop + akcelerometr + magnetometr) |
| Kurs magnetyczny | wektor rotacji |
| Kulka ślizgu (beta) | akcelerometr – przyspieszenie poprzeczne |
| Prędkość + trend 10 s | GPS (prędkość względem ziemi) |
| Kąt drogi, wektor toru lotu (FPV) | GPS + deklinacja magnetyczna (model WMM) |
| Wysokość, V/S | barometr (bez barometru: GPS MSL) |
| Wysokość nad terenem (RA), teren 3D | model terenu Open-Meteo (Copernicus DEM 90 m), siatka 10×10 co 3 km |
| Wiatr, OAT, TAS | prognoza Open-Meteo (10 m, 850/700/500 hPa) + trójkąt prędkości z GPS |
| **QNH** | najbliższy **METAR** (aviationweather.gov) → Open-Meteo `pressure_msl` → barometr + wysokość GPS |

## Obsługa
- PFD jest zawsze **kwadratowy, na środku ekranu**, działa w pionie i poziomie.
- Telefon trzymaj **pionowo, ekranem do siebie** (jak przyrząd na desce).
- **Długie przytrzymanie** – kalibracja poziomu.
- **Dotknięcie okna ciśnienia** – przełączenie QNH / STD.
- Przycisk **≡** – menu: motyw, kalibracja, hPa/inHg, FPV, aktualizacje.

## Przyrządy
A320, ATR 72-600, Boeing 737, 787, Embraer E190, Garmin G1000 z widokiem syntetycznym 3D,
panele analogowe: Cessna 172, Robinson R44 (z G-metrem), szybowiec (wariometr TE w m/s, km/h, metry).

## Ostrzeżenia
Callouty wysokości radiowej (2500…10), „bank angle”, „sink rate”, „pull up”, clacker przekroczenia prędkości,
stall horn oraz dźwiękowy wariometr szybowcowy. Menu → *Test ostrzeżeń* odtwarza wszystkie.

## Aktualizacje
Każdy wypchnięty tag `vX.Y.Z` buduje podpisany APK i publikuje **GitHub Release** o tej samej nazwie.
Aplikacja co 6 h (i przy starcie) sprawdza najnowszy release i proponuje instalację.

> Nie do nawigacji lotniczej.

---

**Projekt i wykonanie: [redzikowski.com](https://redzikowski.com)**

<a href="https://buycoffee.to/adamredzikowski" target="_blank"><img src="https://buycoffee.to/static/img/share/share-button-dark--pl.png" style="width: 351px; height: 92px" width="351" height="92" alt="Postaw kawę dla adamredzikowski na buycoffee.to"></a>
<a href="https://paypal.me/AdamRedzikowski" target="_blank"><img src="https://img.shields.io/badge/PayPal-Wesprzyj%20przez%20PayPal-0070ba?style=for-the-badge&logo=paypal&logoColor=white" height="46" alt="Wesprzyj przez PayPal"></a>

## Plakaty

<!-- posters:start -->
<p align="center">
  <img src="docs/posters/android.png" alt="OpenPFD – Android" width="460">
</p>

<p align="center"><a href="https://redzikowski.com/portfolio/openpfd">redzikowski.com/portfolio/openpfd</a></p>
<!-- posters:end -->
