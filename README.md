# Technik programista - klasa 4 - materiały

Repozytorium z materiałami na zajęcia. Tu trafiają instrukcje, wzory i zadania. Wasze projekty trzymacie na **własnych** kontach GitHub.

## Materiały

| Nr | Plik                                                                   | Czego dotyczy                                                                              |
|---|------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| 01 | [Git i GitHub - wstęp](01_Git_i_GitHub_wstep.pdf)                      | instalacja, konfiguracja, pierwsze repo, commity, README, .gitignore, usuwanie poświadczeń |
| 02 | [Agenci kodujący](02_Agenci_kodujacy_Claude_Code_Codex_Gemini.pdf)     | Claude Code, Codex CLI, Gemini CLI - instalacja, użycie, zasady pracy z LLM                |
| 03 | [MVC i MTV](03_MVC_i_MTV.pdf)                                          | trzy warstwy, przepływ żądania, MTV w Django, gdzie to jest we Flasku / ASP.NET / React |
| 04 | [Flask – start](04_Flask_start_Hello_World.pdf)                        | venv, pip, Hello World, trasy, HTTP w zakładce Network |
| 05 | [Flask – dynamiczne ścieżki](05_Flask_dynamiczne_sciezki.pdf)          | `<imie>`, `<int:id>`, query string, url_for, redirect, abort |
| 06 | [Flask – HTML i szablony](06_Flask_HTML_i_szablony.pdf)                | Jinja2: zmienne, if, for, extends/block, CSS, formularze GET/POST |
| 07 | [Flask – modele i baza](07_Flask_modele_i_baza_danych.pdf)             | SQLAlchemy, SQLite, CRUD, models.py, pełne MVC |
| 08 | [Porządki po Flasku](08_Porzadki_standardy_HTTP_CRUD_dokumentacja.pdf) | angielski w kodzie, PEP 8 + ruff, kody HTTP, CRUD i metody, docstringi, Conventional Commits, Definition of Done |
| 09 | [Markdown](09_Markdown_podstawy.pdf)                                   | składnia .md, szablon README, zasady – od tej pory materiały w .md |
| 10 | [Django – start](10_Django_start.md)                                   | instalacja, projekt i aplikacja, dwa `urls.py`, Hello World, konwertery, `request.GET`, `reverse`, `Http404` |
| 11 | [Django – szablony i formularze](11_Django_szablony_i_formularze.md)   | DTL vs Jinja2, `base.html`, `{% static %}`, `{% url %}`, `forms.Form`, `is_valid`/`cleaned_data`, `clean_<pole>`/`clean`, CSRF, formularz GET |
| 12 | [Django – modele, migracje, admin](12_Django_modele_migracje_admin.md) | `models.Model`, `makemigrations`/`migrate`, ORM i lookupy, `ForeignKey`, panel admina, `ModelForm`, edycja i usuwanie, pełne MTV |


## Ścieżka mobilna (równolegle, Java)
 
| Nr | Plik | Czego dotyczy |
|---|---|---|
| M01 | [Android – start](M01_Android_start_Java.md) | Android Studio, Empty Views Activity, struktura projektu, Activity + layout, emulator i telefon, Logcat |
| M02 | [Android – widgety, zdarzenia, cykl życia](M02_Android_widgety_zdarzenia_cykl_zycia.md) | LinearLayout, EditText i inne widgety, listenery, walidacja, cykl życia Activity, `onSaveInstanceState`, kalkulator BMI |
| M03 | [Android – Intent, Toolbar, menu](M03_Android_Intent_Toolbar_menu.md) | druga Activity, extras, `registerForActivityResult`, Toolbar i strzałka wstecz, menu, intenty niejawne (WWW, telefon, udostępnij), back stack |
| M04 | [Android – RecyclerView, model, dialogi](M04_Android_RecyclerView_model_dialogi.md) | klasa `Product` (POO, Serializable), repozytorium-singleton, `RecyclerView` + Adapter + ViewHolder, klik → szczegóły po id, `AlertDialog`, Snackbar z cofnięciem, testy JUnit |

## Jak używać LLM
 
[PROMPTS.md](PROMPTS.md) – jak pytać, żeby się nauczyć, a jak pytać, żeby dostać jedynkę. Przeczytaj przed następnym „zrób zadanie”.

## Zasady na zajęciach

1. Każdy projekt -> osobne repozytorium na Twoim GitHubie, publiczne.
2. Koniec zajęć -> `commit` + `push`. Nie ma pusha, nie ma dowodu.
3. Każde repo ma `README.md` i `.gitignore`.
4. LLM wolno używać. Ale na następnych zajęciach pytam o kod. Wiesz, co robi każda linia - OK. Nie wiesz - do poprawy.
5. Komputery w pracowni są wspólne: na koniec zajęć **usuwasz poświadczenia GitHub** (instrukcja w materiale 01, rozdział 11).

## Plan na rok (w skrócie)

Git -> Flask -> Django -> Django REST -> React -> Android -> integracja. Jeden projekt (Twoja domena: sklep / portal / rezerwacje / ogłoszenia) rozwijany przez wszystkie technologie.

## Kontakt

Bartosz Bryniarski - bartosz@bryniarski.pl