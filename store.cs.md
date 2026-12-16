[Profil](README.cs.md) · [Všechny projekty](catalog.cs.md) · [English](store.md)

# Nainstalovat Jirka Store

Vyber svoje zařízení. Pro Windows a Android začne stahování rovnou. U Linuxu a Macu si ještě vybereš procesor.

<p align="center">
<a href="https://github.com/Jirkas-prog/jirka-store/releases/download/v2.2.0/JirkaStore.exe"><img src="assets/store-windows-button.webp" width="145" alt="Stáhnout EXE pro Windows 10 a 11 x64"></a>
<a href="https://github.com/Jirkas-prog/jirka-store/releases/download/v1.0.2/JirkaStore.apk"><img src="assets/store-android-button.webp" width="145" alt="Stáhnout APK pro telefon s Androidem 9+"></a>
<a href="https://github.com/Jirkas-prog/jirka-store/releases/download/v1.0.2/JirkaStore.apk"><img src="assets/store-tablet-button.webp" width="145" alt="Stáhnout APK pro tablet s Androidem 9+"></a>
<a href="#linux"><img src="assets/store-linux-button.webp" width="145" alt="Linux · Vybrat procesor"></a>
<a href="#mac"><img src="assets/store-mac-button.webp" width="145" alt="Mac · Vybrat procesor"></a>
</p>

**Windows 10 a 11** · Stáhni [JirkaStore.exe](https://github.com/Jirkas-prog/jirka-store/releases/download/v2.2.0/JirkaStore.exe) nebo [ZIP s návodem](https://github.com/Jirkas-prog/jirka-store/releases/download/v2.2.0/JirkaStore-Windows-2.2.0.zip). Zavři starší verzi a spusť nový soubor. Potřebuješ 64bitový systém x64.

**Android 9 a novější** · Telefon i tablet používají [stejné APK 1.0.2](https://github.com/Jirkas-prog/jirka-store/releases/download/v1.0.2/JirkaStore.apk). Otevři stažený soubor a potvrď instalaci v Androidu. Mobilní obchod zobrazuje jen aplikace pro Android.

## Aktualizace obchodu

Na počítači od verze 2.2.0 stačí potvrdit aktualizaci. Store ověří stažený balíček a znovu se otevře. Volbu **Později** můžeš kdykoliv změnit v části **Aktualizace**. Ze starší verze přejdi jednou ručně. Aplikaci rozbal do složky, kam můžeš zapisovat.

Na Androidu potvrď instalaci v systému. Po dokončení může být nutné klepnout na **Otevřít**.

## Linux

**[Stáhnout pro x64](https://github.com/Jirkas-prog/jirka-store/releases/download/v2.2.0/JirkaStore-Linux-x64-2.2.0.tar.gz)** · **[Stáhnout pro ARM64](https://github.com/Jirkas-prog/jirka-store/releases/download/v2.2.0/JirkaStore-Linux-arm64-2.2.0.tar.gz)**

Příkaz `uname -m` vypíše typ procesoru. Pro `x86_64` zvol x64, pro `aarch64` zvol ARM64. Rozbal archiv a v rozbalené složce spusť `./bin/JirkaStore`.

## Mac

**[Stáhnout pro čip Apple](https://github.com/Jirkas-prog/jirka-store/releases/download/v2.2.0/JirkaStore-macOS-arm64-2.2.0.zip)** · **[Stáhnout pro Intel](https://github.com/Jirkas-prog/jirka-store/releases/download/v2.2.0/JirkaStore-macOS-x64-2.2.0.zip)**

V nabídce Apple otevři **O tomto Macu**. Pro čipy řady M zvol verzi pro čip Apple. Pro procesor Intel vyber verzi Intel. Rozbal ZIP a otevři `Jirka Store.app`.

> Balíčky pro Mac mají místní podpis ad hoc a neprošly notarizací u Applu. macOS proto může spuštění zablokovat.

## První spuštění na počítači

Vyber si **Dok** s velkými ikonami nebo **Pracovní stůl** se seznamem aplikací a náhledy. V nastavení můžeš vzhled kdykoli přepnout. Oblíbené položky zůstanou uložené.

| [Dok](assets/jirka-store.webp) | [Pracovní stůl](assets/store-desk.webp) |
| --- | --- |
| [![Dok s oblíbenými aplikacemi na spodní liště](assets/jirka-store.webp)](assets/jirka-store.webp) | [![Pracovní stůl s přehledem kategorií a podrobnostmi o aplikaci](assets/store-desk.webp)](assets/store-desk.webp) |

[Ukázat výběr vzhledu při prvním spuštění](assets/store-welcome.webp)

### Ověření verze 2.2.0

Aplikaci jsme spustili ve Windows x64 i v Linuxu x64 přes WSL. U Linuxu ARM64 a obou verzí pro Mac jsme zkontrolovali obsah archivů bez spuštění aplikace.

[Kontrolní součty SHA-256 pro počítače](https://github.com/Jirkas-prog/jirka-store/releases/download/v2.2.0/SHA256SUMS.txt) · [Kontrolní součet APK](https://github.com/Jirkas-prog/jirka-store/releases/download/v1.0.2/SHA256SUMS.txt) · [Katalog JSON](https://github.com/Jirkas-prog/jirka-store/blob/main/catalog/desktop.json) · [Zdrojový kód](https://github.com/Jirkas-prog/jirka-store) · [Všechna vydání](https://github.com/Jirkas-prog/jirka-store/releases)
