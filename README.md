# Fast-translate

# Fast Translate 1.1

[English](#english) | [Srpski](#srpski) | [What's New / Šta je novo](WHATS_NEW.md)

![Fast Translate 1.1](../Images/main_window.png)

![Context menu](../Images/context_menu.png)

![Settings](../Images/settings.png)

---

## English

**Fast Translate 1.1** is a lightweight, fast, and fully accessible Windows translator written in pure C++ (Win32 API), designed specifically for screen reader users (NVDA, JAWS, and others).

### Multilingual Interface

- Automatically detects your Windows language on first launch: Serbian (Latin or Cyrillic system) starts in Serbian Latin (`Brzi prevod 1.1`), Croatian starts in Croatian (`Brzi prijevod 1.1`), German starts in German (`Schnellübersetzer 1.1`), and all other languages start in English (`Fast Translate 1.1`).
- You can switch the interface language at any time using `Ctrl+Shift+L` or from the context menu (*Program language*) without restarting.
- Built-in Help (`F1`) is fully localized in Serbian, Croatian, German, and English.

### Features That Set It Apart

- **Automatic focus and screen reader announcement:** as soon as a translation finishes, focus automatically moves to the *Translated text* field and the screen reader speaks the result automatically — using the official **NVDA Controller Client** (so announcements work reliably even from the background or system tray while in chat apps) with automatic fallback to Windows UI Automation for JAWS and Narrator.
- **Clean, uncluttered keyboard navigation:** every field and button has a proper label and a direct `Alt` mnemonic, language dropdowns support fast multi-letter type-ahead (`sr`, `ru`, `en`...), and the entire main window follows a logical `Tab` / `Shift+Tab` order (*Source language* → *Target language* → *Swap languages*, followed by *Translate* and *Translated text*).
- **Per-service language filtering and two service modes:** switch services quickly from a list right inside the main window, or enable multi-service mode in Settings to compare results from several engines at once. Language lists automatically show only languages supported by the active service(s), and unsupported services are silently skipped in multi-service mode.
- **Translate from any application (`Ctrl+Shift+Q`, customizable):** highlight text, copy text, or focus a message, link, button, checkbox, radio button, tab, or menu item anywhere in Windows (Telegram, TeamTalk, Discord, browsers, dialogs, etc.) and press `Ctrl+Shift+Q`. Choose one of three actions in *Settings → Shortcuts*: open the window focused on the translation, silently copy to clipboard, or replace the selected original text directly with the translation when inside an editable field (automatically skipping paste on read-only fields, lists, links, and UI controls).
- **Optional show-window shortcut:** in *Settings → Shortcuts*, you can enable a dedicated global shortcut to bring up and focus the main window from anywhere, or minimize it back to the system tray when already active (disabled by default; `Ctrl+Shift+G` when enabled, customizable by pressing any combination).
- **Smart automatic language swap (`Ctrl+Shift+A`) and global swap (`Ctrl+Shift+U`):** when two specific languages are selected, Fast Translate detects when your text is already in the target language and automatically translates in the opposite direction. You can also swap languages manually from any app with `Ctrl+Shift+U`, with immediate screen reader announcement of the new direction.
- **Auto-clearing input with optional in-memory history:** after a successful translation, the input box clears automatically for your next query, while the last 20 translations stay in RAM when *Keep translation history* is enabled in Settings (`Ctrl+R`, `Ctrl+B`, `Ctrl+F`). If disabled, history items are hidden from the context menu. Nothing is written to disk.
- **Dictionary definitions for single words (`Ctrl+Shift+W`):** when translating a single word with Google Translate, part-of-speech and alternative meanings are automatically appended below the translation.
- **Bilingual paragraph view (`Ctrl+Shift+D`):** toggle an alternating view showing each original paragraph followed immediately by its translation.
- **Plain `.txt` file support (`Ctrl+O` / `Ctrl+S`):** load `.txt` files (auto-detecting UTF-8, UTF-16, and ANSI) and save translations as clean UTF-8 without BOM.
- **Subtle audio cues and instant cancel:** gentle tones for translation start, completion, errors, and key actions (never beeping on `Tab` navigation), plus pressing `Escape` during a long translation cancels it immediately.

### Installation and Portable Use

- **Installer (`FastTranslate_1.1_Setup.exe`):** multilingual installer (English, Serbian Latin, Croatian, German) that installs into `%LOCALAPPDATA%` without requiring administrator rights.
- **Portable (`FastTranslate_Portable`):** run `FastTranslate.exe` directly from any folder. Keep the `engine` subfolder next to `FastTranslate.exe`; all settings are saved locally in `FastTranslate.ini`.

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
- `Ctrl+Shift+Q`: translate selected, copied, or focused text from any Windows application (customizable in *Settings → Shortcuts*)
- Optional global show-window shortcut: disabled by default; enable and set any key combination in *Settings → Shortcuts* (`Ctrl+Shift+G` default when enabled)
- `Applications key` or `Shift+F10`: context menu
- `Ctrl+Shift+B`: Quick settings submenu (bilingual view, dictionary definitions, smart language swap)
- `Ctrl+Shift+P`: Program settings (*General*, *Shortcuts*, *Translation services*)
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

**Fast Translate 1.1** is not a standalone translation engine and does not run its own translation servers. It relies on the free command-line translation utility **Balabolka (`baltran`)** created and actively maintained by **Ilya Morozov**.

Sincere thanks to Ilya Morozov for developing and maintaining `baltran`, which makes this accessible desktop tool possible.

- Official Balabolka website: https://www.cross-plus-a.com/
- `baltran` utility page: https://www.cross-plus-a.com/btranslate.htm
- Direct download (`baltran.zip`): https://www.cross-plus-a.com/baltran.zip

*Note: `baltran` is freeware for non-commercial use and distribution under the author's license terms.*

---

## Srpski

**Brzi prevod 1.1 (Fast Translate 1.1)** je lagan, brz i potpuno pristupačan prevodilac za Windows, napisan u čistom C++ (Win32 API) i prilagođen korisnicima čitača ekrana (NVDA, JAWS i drugi).

### Višejezični interfejs

- Automatski prepoznaje jezik tvog sistema pri pokretanju: srpski (latinica ili ćirilica) pokreće program na srpskoj latinici (`Brzi prevod 1.1`), hrvatski na hrvatskom (`Brzi prijevod 1.1`), nemački na nemačkom (`Schnellübersetzer 1.1`), a svi ostali jezici na engleskom (`Fast Translate 1.1`).
- Jezik programa možeš promeniti u svakom trenutku prečicom `Ctrl+Shift+L` ili u kontekst meniju (*Jezik programa*), bez ponovnog pokretanja.
- Ugrađena Pomoć (`F1`) kompletno je napisana na srpskom, hrvatskom, nemačkom i engleskom jeziku.

### Šta Brzi prevod izdvaja od drugih prevodilaca

- **Automatski fokus i čitanje prevoda:** čim se tekst prevede, fokus se automatski prebacuje na polje *Prevedeni tekst*, a čitač ekrana automatski pročita rezultat preko zvaničnog **NVDA Controller Client** modula (radi pouzdano i iz pozadine ili traya dok si u chat programima), uz automatsku podršku za Windows UI Automation (JAWS, Narrator).
- **Čista tastaturska navigacija bez zatrpavanja:** svako polje i svako dugme ima jasnu labelu i direktnu `Alt` prečicu, liste jezika podržavaju brzo kucanje više slova (`sr`, `ru`, `en`...), a glavni prozor prati logičan `Tab` / `Shift+Tab` redosled (*Izvorni jezik* → *Ciljni jezik* → *Obrni jezike*, pa *Prevedi* i *Prevedeni tekst*).
- **Filtriranje jezika po servisu i dva režima rada:** brzo menjanje servisa u listi glavnog prozora ili više servisa odjednom iz podešavanja za upoređivanje prevoda. U listama jezika prikazuju se samo jezici koje izabrani servisi zaista podržavaju, a u režimu više servisa nepodržani servisi se tiho preskaču.
- **Prevođenje iz bilo kog programa (`Ctrl+Shift+Q`, podesivo):** označi tekst, kopiraj tekst ili stani na poruku u chat listi, link, dugme, polje za potvrdu, radio dugme, karticu ili stavku menija bilo gde u Windowsu (Telegram, TeamTalk, Discord, pregledači, dijalozi i sl.) i pritisni `Ctrl+Shift+Q`. U *Podešavanja → Prečice* biraš jednu od tri radnje: otvori prozor sa prevodom, tiho kopiraj u clipboard, ili direktno zameni selektovani tekst originala prevodom u edit poljima (uz automatsku zaštitu da nikad ne lepi u read-only polja, liste, linkove i UI kontrole).
- **Opciona prečica prikaza programa:** u *Podešavanja → Prečice* možeš uključiti posebnu globalnu prečicu koja iz bilo kog programa otvara i fokusira glavni prozor, a ponovnim pritiskom ga minimizuje nazad u sistemsku traku (isključena po zadatom; kada se uključi podrazumevano je `Ctrl+Shift+G` i menja se pritiskom željene kombinacije).
- **Pametno obrtanje jezika (`Ctrl+Shift+A`) i globalno obrtanje (`Ctrl+Shift+U`):** kada su izabrana dva konkretna jezika, program sam prepoznaje kada je tekst već na ciljnom jeziku i automatski prevodi u obrnutom smeru. Jezike možeš ručno obrnuti i globalnom prečicom `Ctrl+Shift+U` iz bilo kog programa, uz izgovor novog smera preko čitača ekrana.
- **Automatsko brisanje unosa i opciona istorija u memoriji:** polje za unos se automatski briše nakon uspešnog prevoda, dok poslednjih 20 prevoda ostaje u RAM-u kada je uključena opcija *Čuvaj istoriju prevoda* u Podešavanjima (`Ctrl+R`, `Ctrl+B`, `Ctrl+F`). Ako se isključi, stavke istorije se sakrivaju iz kontekst menija. Ništa se ne snima na disk.
- **Rečničke definicije za pojedinačne reči (`Ctrl+Shift+W`):** za jednu reč preko Google Translate servisa automatski dodaje vrstu reči i dodatna značenja.
- **Dvojezični prikaz (`Ctrl+Shift+D`):** pasus originala pa odmah ispod pasus prevoda.
- **Rad sa `.txt` datotekama (`Ctrl+O` i `Ctrl+S`):** učitavanje `.txt` fajlova (automatsko prepoznavanje UTF-8, UTF-16 i ANSI) i snimanje prevoda u čist UTF-8 bez BOM-a.
- **Nenametljivi zvučni signali i trenutno otkazivanje:** tihi tonovi bez ozvučavanja pritiska na `Tab`, a taster `Escape` dok prevod traje odmah prekida prevođenje.

### Instalacija i portabilna verzija

- **Instalacija (`FastTranslate_1.1_Setup.exe`):** višejezični instalacioni vodič (srpski latinica, hrvatski, nemački, engleski) koji se instalira u `%LOCALAPPDATA%` bez potrebe za administratorskim pravima.
- **Portabilna verzija (`FastTranslate_Portable`):** pokreni `FastTranslate.exe` direktno iz bilo kog foldera. Podfolder `engine` mora ostati pored `FastTranslate.exe`, a sva podešavanja se čuvaju lokalno u `FastTranslate.ini`.

### Podržani servisi za prevođenje

- Google Translate
- Microsoft (Bing)
- Yandex Translate
- LibreTranslate
- Lingvanex
- Lingea
- iTranslate
- Systran

### Glavne prečice sa tastature

- `Ctrl+Enter` ili `Alt+P`: prevedi
- `Ctrl+Shift+Q`: prevedi označeni, kopirani ili fokusirani tekst iz bilo kog programa (podesivo u *Podešavanja → Prečice*)
- Opciona globalna prečica prikaza programa: isključena po zadatom; uključuje se i podešava pritiskom željene kombinacije u *Podešavanja → Prečice* (podrazumevano `Ctrl+Shift+G` kada se uključi)
- `Aplikacioni taster` ili `Shift+F10`: kontekst meni
- `Ctrl+Shift+B`: podmeni Brza podešavanja (dvojezični prikaz, definicije iz rečnika, pametno obrtanje jezika)
- `Ctrl+Shift+P`: Podešavanja programa (*Opšte*, *Prečice*, *Servisi za prevođenje*)
- `Ctrl+Shift+L`: podmeni Jezik programa
- `F1`: Pomoć (`Escape` za zatvaranje)
- `Ctrl+O`: učitaj `.txt` datoteku
- `Ctrl+S`: sačuvaj prevod kao `.txt` datoteku (čist UTF-8 bez BOM-a)
- `Ctrl+Shift+C`: kopiraj ceo prevedeni tekst u clipboard
- `Ctrl+R`: vrati poslednji tekst za prevod
- `Ctrl+B` / `Ctrl+F`: prethodni / sledeći prevod iz istorije u memoriji
- `Ctrl+Shift+D`: uključi/isključi dvojezični prikaz
- `Ctrl+Shift+W`: uključi/isključi definicije iz rečnika za pojedinačne reči
- `Ctrl+Shift+A`: uključi/isključi pametno obrtanje jezika
- `Ctrl+L`, `Alt+O` ili globalno `Ctrl+Shift+U`: obrni izvorni i ciljni jezik
- `Ctrl+Delete`: očisti oba polja
- `Escape`: otkaži prevod dok traje, ili minimizuj u sistemsku traku (ako je uključeno u podešavanjima)
- `Ctrl+X` ili `Alt+F4`: izlaz iz programa

### Zasluge i zahvalnost

**Brzi prevod 1.1 (Fast Translate 1.1)** nije samostalan prevodilac, već se za povezivanje sa onlajn servisima oslanja na besplatni konzolni alat **Balabolka (`baltran`)**, autora **Ilje Morozova (Ilya Morozov)**.

Veliko hvala autoru Balabolke na izradi i redovnom održavanju alata `baltran`.

- Zvanični sajt Balabolke: https://www.cross-plus-a.com/
- Stranica alata `baltran`: https://www.cross-plus-a.com/btranslate.htm
- Direktno preuzimanje `baltran.zip`: https://www.cross-plus-a.com/baltran.zip

*Napomena: `baltran` je besplatan alat za nekomercijalnu upotrebu i distribuciju pod uslovima licence autora.*


**Verzija:** 1.1

## Šta je novo

# What's New / Šta je novo

[English](#english) | [Srpski](#srpski)

---

## English

### Version 1.1

- **Dedicated Shortcuts category in Settings and Show/Hide-window shortcut:** global shortcuts are now grouped in their own *Shortcuts* category in Program settings (`Ctrl+Shift+P`), including the shortcut to translate from other applications (default `Ctrl+Shift+Q`, customizable) and a new optional shortcut to show and focus the program window or minimize it back to the system tray when already active (disabled by default; `Ctrl+Shift+G` when enabled, customizable by pressing any combination).
- **Expanded focus-based translation without copying (`Ctrl+Shift+Q`):** in addition to list, tree, and table items, pressing the global shortcut without copying now also translates focused links, buttons, checkboxes, radio buttons, tabs, and menu items (while never pasting into those controls).
- **More reliable automatic NVDA speech:** removed the 2,500-character cutoff that previously skipped longer translations; invisible Unicode/control characters (often present around links) are now stripped, translations are spoken line by line, speech timing after paste (`Ctrl+V`) and focus switches is improved, and service errors in background modes are spoken automatically when auto-read is enabled.
- **More reliable smart language swap (`Ctrl+Shift+A`):** when the first translation pass returns text identical to the original, the program now always flips the language direction even if the service returned an inaccurate language detection header.
- **German interface language (`Deutsch`) and localized titles:** added full German localization (`Schnellübersetzer 1.1`) for the interface, Help (`F1`), language names, and installer (with automatic detection on German Windows systems), and localized the application window titles across all languages (`Fast Translate 1.1`, `Brzi prevod 1.1`, `Brzi prijevod 1.1`, `Schnellübersetzer 1.1`).
- **Improved main window control order:** language selection is now ordered as *Source language* → *Target language* → *Swap languages* (followed by *Translate* and *Translated text*), making keyboard navigation between source and target languages faster without stepping over the swap button.

---

## Srpski

### Verzija 1.1

- **Posebna kategorija Prečice u Podešavanjima i prečica prikaza programa:** globalne prečice su izmeštene u posebnu kategoriju *Prečice* u Podešavanjima programa (`Ctrl+Shift+P`), gde se nalaze prečica za prevođenje iz drugih aplikacija (podrazumevano `Ctrl+Shift+Q`, podesivo) i nova opciona prečica prikaza programa koja otvara i fokusira glavni prozor, a ponovnim pritiskom ga minimizuje nazad u sistemsku traku (isključena po zadatom; kada se uključi podrazumevano je `Ctrl+Shift+G` i menja se pritiskom željene kombinacije).
- **Prošireno prevođenje na fokusu bez kopiranja (`Ctrl+Shift+Q`):** pored stavki u listama, stablima i tabelama, globalna prečica bez prethodnog kopiranja sada hvata i fokusirane linkove, dugmad, polja za potvrdu, radio dugmad, kartice (tabove) i stavke menija (uz zaštitu da nikad ne lepi u te kontrole).
- **Pouzdanije automatsko čitanje u NVDA:** uklonjeno je ograničenje od 2500 znakova zbog kog duži prevodi nisu bili pročitani; nevidljivi Unicode i kontrolni znakovi (česti oko linkova) se sada uklanjaju, prevod se čita red po red, poboljšan je tajming posle lepljenja (`Ctrl+V`) i prebacivanja fokusa, a poruke o grešci servisa u pozadinskom režimu se takođe izgovaraju kada je automatsko čitanje uključeno.
- **Pouzdanije pametno okretanje jezika (`Ctrl+Shift+A`):** kada prvi pokušaj prevoda vrati tekst identičan originalu, program sada uvek okreće smer i prevodi na drugi jezik, čak i ako je servis pogrešno označio prepoznati jezik.
- **Dodat nemački jezik prikaza (`Deutsch`) i lokalizovani naslovi:** dodat je kompletan prevod programa, pomoći (`F1`), naziva jezika i instalacije na nemački (`Schnellübersetzer 1.1`), uz automatsko prepoznavanje na nemačkim Windows sistemima, a naziv prozora se sada prilagođava izabranom jeziku (`Brzi prevod 1.1`, `Brzi prijevod 1.1`, `Schnellübersetzer 1.1`, `Fast Translate 1.1`).
- **Unapređen raspored polja i dugmadi u glavnom prozoru:** red za jezike je sada poređan kao *Izvorni jezik* → *Ciljni jezik* → *Obrni jezike* (a zatim dugme *Prevedi* i *Prevedeni tekst*), pa se `Tab`-om prelazi direktno sa izvornog na ciljni jezik bez preskakanja dugmeta za obrtanje.


## Preuzimanje

- [Preuzmi FastTranslate_1.1_Setup.exe](https://github.com/kuranovicka/Fast-translate/releases/download/v1.1/FastTranslate_1.1_Setup.exe)
- [Preuzmi FastTranslate_Portable.zip](https://github.com/kuranovicka/Fast-translate/releases/download/v1.1/FastTranslate_Portable.zip)
- [Stranica izdanja (Release)](https://github.com/kuranovicka/Fast-translate/releases/tag/v1.1)

**Veb stranica aplikacije:** https://kuranovicka.github.io/

## Slike aplikacije

![Slika aplikacije 1](screenshots/context_menu.png)

![Slika aplikacije 2](screenshots/main_window.png)

![Slika aplikacije 3](screenshots/settings.png)

---
*Objavljeno pomoću programa GH Programs.*
