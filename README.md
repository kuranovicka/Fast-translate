# Fast translate

# Fast Translate 1.0

[English](#english) | [Srpski](#srpski)

![Fast Translate 1.0](../Images/main_window.png)

![Context menu](../Images/context_menu.png)

---

## English

**Fast Translate 1.0** is a lightweight, fast, and fully accessible Windows translator written in pure C++ (Win32 API), designed specifically for screen reader users (NVDA, JAWS, and others).

### Multilingual Interface

- Automatically detects your Windows language on first launch: Serbian (Latin or Cyrillic system) starts in Serbian Latin, Croatian starts in Croatian, and all other languages start in English.
- You can switch the interface language at any time using `Ctrl+Shift+L` or from the context menu (*Program language*) without restarting.
- Built-in Help (`F1`) is fully localized in Serbian, Croatian, and English.

### Features That Set It Apart

- **Automatic focus and screen reader announcement:** as soon as a translation finishes, focus automatically moves to the *Translated text* field and the screen reader speaks the result automatically — using the official **NVDA Controller Client** (so announcements work reliably even from the background or system tray while in chat apps) with automatic fallback to Windows UI Automation for JAWS and Narrator.
- **Clean, uncluttered keyboard navigation:** every field and button has a proper label and a direct `Alt` mnemonic, language dropdowns support fast multi-letter type-ahead (`sr`, `ru`, `en`...), and the entire main window follows a logical `Tab` / `Shift+Tab` order.
- **Per-service language filtering and two service modes:** switch services quickly from a list right inside the main window, or enable multi-service mode in Settings to compare results from several engines at once. Language lists automatically show only languages supported by the active service(s), and unsupported services are silently skipped in multi-service mode.
- **Translate from any application (`Ctrl+Shift+Q`, customizable):** highlight text, copy text, or focus a message in a chat list (Telegram, TeamTalk, Discord, etc.) anywhere in Windows and press `Ctrl+Shift+Q`. Choose one of three actions: open the window focused on the translation, silently copy to clipboard, or replace the selected original text directly with the translation when inside an editable field (automatically skipping paste on read-only fields and lists).
- **Smart automatic language swap (`Ctrl+Shift+A`) and global swap (`Ctrl+Shift+U`):** when two specific languages are selected, Fast Translate detects when your text is already in the target language and automatically translates in the opposite direction. You can also swap languages manually from any app with `Ctrl+Shift+U`, with immediate screen reader announcement of the new direction.
- **Auto-clearing input with optional in-memory history:** after a successful translation, the input box clears automatically for your next query, while the last 20 translations stay in RAM when *Keep translation history* is enabled in Settings (`Ctrl+R`, `Ctrl+B`, `Ctrl+F`). If disabled, history items are hidden from the context menu. Nothing is written to disk.
- **Dictionary definitions for single words (`Ctrl+Shift+W`):** when translating a single word with Google Translate, part-of-speech and alternative meanings are automatically appended below the translation.
- **Bilingual paragraph view (`Ctrl+Shift+D`):** toggle an alternating view showing each original paragraph followed immediately by its translation.
- **Plain `.txt` file support (`Ctrl+O` / `Ctrl+S`):** load `.txt` files (auto-detecting UTF-8, UTF-16, and ANSI) and save translations as clean UTF-8 without BOM.
- **Subtle audio cues and instant cancel:** gentle tones for translation start, completion, errors, and key actions (never beeping on `Tab` navigation), plus pressing `Escape` during a long translation cancels it immediately.
- **Portable configuration and no admin rights required:** all settings live in `FastTranslate.ini` next to the executable, and the multilingual installer defaults to the user's `%LOCALAPPDATA%` folder.

### Supported Translation Services

- Google Translate
- Microsoft (Bing)
- Yandex Translate
- LibreTranslate
- Lingvanex
- Lingea
- iTranslate
- Systran

### Main Keyboard Shortcuts

- `Ctrl+Enter` or `Alt+R`: translate
- `Ctrl+Shift+Q`: translate selected or copied text from any Windows application
- `Applications key` or `Shift+F10`: context menu
- `Ctrl+Shift+B`: Quick settings submenu (bilingual view, dictionary definitions, smart language swap)
- `Ctrl+Shift+P`: Program settings
- `Ctrl+Shift+L`: Program language submenu
- `F1`: Help (`Escape` to close)
- `Ctrl+O`: load `.txt` file
- `Ctrl+S`: save translation as `.txt` file (UTF-8 without BOM)
- `Ctrl+Shift+C`: copy entire translation to clipboard
- `Ctrl+R`: restore last translated input text
- `Ctrl+B` / `Ctrl+F`: previous / next translation from in-memory history
- `Ctrl+Shift+D`: toggle bilingual paragraph view
- `Ctrl+Shift+W`: toggle dictionary definitions for single words
- `Ctrl+Shift+A`: toggle smart automatic language swap
- `Ctrl+L`, `Alt+W`, or globally `Ctrl+Shift+U`: swap source and target languages
- `Ctrl+Delete`: clear both fields
- `Escape`: cancel an active translation, or minimize to system tray when idle (if enabled in Settings)
- `Ctrl+X` or `Alt+F4`: exit

### Credits and Acknowledgments

**Fast Translate 1.0** is not a standalone translation engine and does not run its own translation servers. It relies on the free command-line translation utility **Balabolka (`baltran`)** created and actively maintained by **Ilya Morozov**.

Sincere thanks to Ilya Morozov for developing and maintaining `baltran`, which makes this accessible desktop tool possible.

- Official Balabolka website: https://www.cross-plus-a.com/
- `baltran` utility page: https://www.cross-plus-a.com/btranslate.htm
- Direct download (`baltran.zip`): https://www.cross-plus-a.com/baltran.zip

*Note: `baltran` is freeware for non-commercial use and distribution under the author's license terms.*

---

## Srpski

**Fast Translate 1.0** je lagan, brz i potpuno pristupačan prevodilac za Windows, napisan u čistom C++ (Win32 API) i prilagođen korisnicima čitača ekrana (NVDA, JAWS i drugi).

### Višejezični interfejs

- Automatski prepoznaje jezik tvog sistema pri pokretanju: srpski (latinica ili ćirilica) pokreće program na srpskoj latinici, hrvatski na hrvatskom, a svi ostali jezici na engleskom.
- Jezik programa možeš promeniti u svakom trenutku prečicom `Ctrl+Shift+L` ili u kontekst meniju (*Jezik programa*), bez ponovnog pokretanja.
- Ugrađena Pomoć (`F1`) kompletno je napisana na srpskom, hrvatskom i engleskom jeziku.

### Šta Fast Translate izdvaja od drugih prevodilaca

- **Automatski fokus i čitanje prevoda:** čim se tekst prevede, fokus se automatski prebacuje na polje *Prevedeni tekst*, a čitač ekrana automatski pročita rezultat preko zvaničnog **NVDA Controller Client** modula (radi pouzdano i iz pozadine ili traya dok si u chat programima), uz automatsku podršku za Windows UI Automation (JAWS, Narrator).
- **Čista tastaturska navigacija bez zatrpavanja:** svako polje i svako dugme ima jasnu labelu i direktnu `Alt` prečicu, liste jezika podržavaju brzo kucanje više slova (`sr`, `ru`, `en`...), a glavni prozor prati logičan `Tab` / `Shift+Tab` redosled.
- **Filtriranje jezika po servisu i dva režima rada:** brzo menjanje servisa u listi glavnog prozora ili više servisa odjednom iz podešavanja za upoređivanje prevoda. U listama jezika prikazuju se samo jezici koje izabrani servisi zaista podržavaju, a u režimu više servisa nepodržani servisi se tiho preskaču.
- **Prevođenje iz bilo kog programa (`Ctrl+Shift+Q`, podesivo):** označi tekst, kopiraj tekst ili stani na poruku u chat listi (Telegram, TeamTalk, Discord i sl.) bilo gde u Windowsu i pritisni `Ctrl+Shift+Q`. Biraj između tri radnje: otvori prozor sa prevodom, tiho kopiraj u clipboard, ili direktno zameni selektovani tekst originala prevodom u edit poljima (uz automatsku zaštitu da nikad ne lepi u read-only polja i liste).
- **Pametno obrtanje jezika (`Ctrl+Shift+A`) i globalno obrtanje (`Ctrl+Shift+U`):** kada su izabrana dva konkretna jezika, program sam prepoznaje kada je tekst već na ciljnom jeziku i automatski prevodi u obrnutom smeru. Jezike možeš ručno obrnuti i globalnom prečicom `Ctrl+Shift+U` iz bilo kog programa, uz izgovor novog smera preko čitača ekrana.
- **Automatsko brisanje unosa i opciona istorija u memoriji:** polje za unos se automatski briše nakon uspešnog prevoda, dok poslednjih 20 prevoda ostaje u RAM-u kada je uključena opcija *Čuvaj istoriju prevoda* u Podešavanjima (`Ctrl+R`, `Ctrl+B`, `Ctrl+F`). Ako se isključi, stavke istorije se sakrivaju iz kontekst menija.
- **Rečničke definicije za pojedinačne reči (`Ctrl+Shift+W`):** za jednu reč preko Google Translate servisa automatski dodaje vrstu reči i dodatna značenja.
- **Dvojezični prikaz (`Ctrl+Shift+D`):** pasus originala pa odmah ispod pasus prevoda.
- **Rad sa `.txt` datotekama (`Ctrl+O` i `Ctrl+S`):** učitavanje `.txt` fajlova i snimanje prevoda u čist UTF-8 bez BOM-a.
- **Nenametljivi zvučni signali i trenutno otkazivanje:** tihi tonovi bez ozvučavanja pritiska na `Tab`, a taster `Escape` dok prevod traje odmah prekida prevođenje.
- **Bez administratorskih prava:** podešavanja su u `FastTranslate.ini` pored programa, a višejezična instalacija ide u `%LOCALAPPDATA%`.

### Zasluge i zahvalnost

**Fast Translate 1.0** nije samostalan prevodilac, već se za povezivanje sa onlajn servisima oslanja na besplatni konzolni alat **Balabolka (`baltran`)**, autora **Ilje Morozova (Ilya Morozov)**.

Veliko hvala autoru Balabolke na izradi i redovnom održavanju alata `baltran`.

- Zvanični sajt Balabolke: https://www.cross-plus-a.com/
- Stranica alata `baltran`: https://www.cross-plus-a.com/btranslate.htm
- Direktno preuzimanje `baltran.zip`: https://www.cross-plus-a.com/baltran.zip


**Verzija:** 1.0

## Preuzimanje

- [Preuzmi FastTranslate_1.0_Setup.exe](https://github.com/kuranovicka/Fast-translate/releases/download/v1.0/FastTranslate_1.0_Setup.exe)
- [Preuzmi FastTranslate_Portable.zip](https://github.com/kuranovicka/Fast-translate/releases/download/v1.0/FastTranslate_Portable.zip)
- [Stranica izdanja (Release)](https://github.com/kuranovicka/Fast-translate/releases/tag/v1.0)

**Veb stranica aplikacije:** https://kuranovicka.github.io/

## Slike aplikacije

![Slika aplikacije 1](screenshots/context_menu.png)

![Slika aplikacije 2](screenshots/main_window.png)

---
*Objavljeno pomoću programa GH Programs.*
