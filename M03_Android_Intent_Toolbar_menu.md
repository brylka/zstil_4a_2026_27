# Android – wiele ekranów: Intent, Toolbar, menu

**Programowanie aplikacji mobilnych | klasa 4 | materiał M03**

Do tej pory jeden ekran. Prawdziwa aplikacja ma ich kilka: lista → szczegóły → formularz → wstecz. Dziś: jak otworzyć drugi ekran, jak przekazać mu dane, jak dostać dane z powrotem, jak dodać pasek z tytułem i menu, i jak wywołać cudzą aplikację (telefon, przeglądarka, udostępnianie). Wszystko kręci się wokół jednej klasy: **`Intent`**.

---

## Spis treści

1. Intent – list do systemu
2. Drugi ekran: nowa Activity
3. Przekazywanie danych: extras
4. Powrót z wynikiem
5. Toolbar i przycisk „wstecz”
6. Menu
7. Intenty niejawne: zadzwoń, otwórz, udostępnij
8. Stos ekranów i przycisk Back
9. Aplikacja: sklep – lista, szczegóły, dodawanie
10. Najczęstsze problemy
11. Zadania
12. Pytania kontrolne

---

## 1. Intent – list do systemu

W Django przejście między stronami to link: przeglądarka wysyła `GET /products/5/`, serwer odpowiada. W Androidzie nie ma linków. Jest **`Intent`** – obiekt, w którym piszesz „chcę, żeby coś się stało”, i oddajesz go systemowi. System decyduje, kto to obsłuży.

Dwa rodzaje:

| | Jawny (explicit) | Niejawny (implicit) |
|---|---|---|
| mówisz | „otwórz **tę** klasę” | „otwórz **coś**, co umie wyświetlić stronę WWW” |
| przykład | `new Intent(this, DetailActivity.class)` | `new Intent(Intent.ACTION_VIEW, Uri.parse("https://…"))` |
| kto obsłuży | Twoja Activity | przeglądarka, dialer, mapy – co użytkownik ma zainstalowane |
| kiedy | nawigacja wewnątrz aplikacji | wyjście do innych aplikacji |

Odpowiednik z Django: jawny intent = `redirect("shop:product_detail", pk=5)`, niejawny = link do zewnętrznej strony.

Intent niesie:

- **cel** – klasa albo akcja,
- **dane** – `Uri` (adres, numer telefonu) i/lub **extras** (słownik klucz → wartość – jak query string),
- czasem **typ MIME** (`text/plain`) i flagi.

---

## 2. Drugi ekran: nowa Activity

Prawy klik na pakiet `pl.edu._4tp.shopapp` → *New → Activity → Empty Views Activity*. Nazwa: `DetailActivity`. Zostaw *Generate a Layout File* (`activity_detail.xml`). Language: Java. *Finish*.

Studio zrobiło trzy rzeczy:

1. `DetailActivity.java` – klasa z `onCreate` i `setContentView(R.layout.activity_detail)`,
2. `res/layout/activity_detail.xml` – pusty ConstraintLayout,
3. wpis w `AndroidManifest.xml`:

```xml
<activity
    android:name=".DetailActivity"
    android:exported="false" />
```

Ten wpis jest **obowiązkowy**. Zrobisz Activity ręcznie (nowa klasa Java, bez kreatora) i zapomnisz – przy `startActivity` dostaniesz `ActivityNotFoundException: Unable to find explicit activity class`. `exported="false"` = tylko Twoja aplikacja może ją otworzyć. Tylko ekran startowy ma `true`.

### 2.1 Otwieranie

W `MainActivity`:

```java
import android.content.Intent;

buttonDetail.setOnClickListener(v -> {
    Intent intent = new Intent(this, DetailActivity.class);
    startActivity(intent);
});
```

| Element | Co robi |
|---|---|
| `new Intent(this, DetailActivity.class)` | jawny intent: skąd (`this` – kontekst), dokąd (klasa) |
| `startActivity(intent)` | oddaj systemowi. System tworzy `DetailActivity`, woła jej `onCreate`, kładzie na wierzchu |

Uruchom, kliknij. Nowy ekran. Przycisk Back (gest lub strzałka) – wracasz. `MainActivity` nie została zniszczona, tylko zatrzymana (`onPause` → `onStop`), teraz wraca (`onRestart` → `onStart` → `onResume`). Sprawdź w Logcat z logami z M02.

---

## 3. Przekazywanie danych: extras

Ekran szczegółów bez danych jest bezużyteczny. Dane wkładasz do intentu jako **extras** – pary klucz → wartość:

`MainActivity`:

```java
Intent intent = new Intent(this, DetailActivity.class);
intent.putExtra(DetailActivity.EXTRA_NAME, "Laptop");
intent.putExtra(DetailActivity.EXTRA_PRICE, 2999.0);
intent.putExtra(DetailActivity.EXTRA_AVAILABLE, true);
startActivity(intent);
```

`DetailActivity`:

```java
public class DetailActivity extends AppCompatActivity {

    public static final String EXTRA_NAME = "pl.edu._4tp.shopapp.EXTRA_NAME";
    public static final String EXTRA_PRICE = "pl.edu._4tp.shopapp.EXTRA_PRICE";
    public static final String EXTRA_AVAILABLE = "pl.edu._4tp.shopapp.EXTRA_AVAILABLE";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_detail);

        TextView textName = findViewById(R.id.text_name);
        TextView textPrice = findViewById(R.id.text_price);
        TextView textAvailable = findViewById(R.id.text_available);

        Intent intent = getIntent();
        String name = intent.getStringExtra(EXTRA_NAME);
        double price = intent.getDoubleExtra(EXTRA_PRICE, 0.0);
        boolean available = intent.getBooleanExtra(EXTRA_AVAILABLE, false);

        textName.setText(name);
        textPrice.setText(getString(R.string.price_format, price));
        textAvailable.setText(available ? R.string.available_yes : R.string.available_no);
    }
}
```

| Element | Co robi |
|---|---|
| `public static final String EXTRA_NAME = "…"` | klucz jako stała **w klasie, która go odczytuje**. Nadawca używa `DetailActivity.EXTRA_NAME` – literówka to błąd kompilacji, nie `null` w runtime. Prefiks z nazwą pakietu – żeby nie zderzyć się z kluczami innych aplikacji |
| `putExtra(klucz, wartość)` | przeciążona dla `String`, `int`, `double`, `boolean`, tablic, `Serializable`, `Parcelable` |
| `getIntent()` | intent, który otworzył tę Activity |
| `getStringExtra(klucz)` | `null`, jeśli brak |
| `getDoubleExtra(klucz, domyślna)` | typy proste wymagają wartości domyślnej – nie mogą zwrócić `null` |

Sprawdź typ przy odczycie: `putExtra("x", 5)` (int) i `getDoubleExtra("x", 0)` – dostaniesz `0`, bo szuka `double`, a jest `int`. Bez błędu. Takie rzeczy trwają godzinę.

Cały obiekt (`Product` z polami) – dwie drogi: klasa `implements Serializable` + `putExtra("product", product)` + `(Product) getSerializableExtra("product")` – proste, wolne; albo `Parcelable` – szybkie, więcej kodu. Zrobimy to w M04, gdy będzie klasa modelu. Dziś: pola osobno.

Ograniczenie: extras mają limit ~1 MB (`TransactionTooLargeException`). Lista 10 000 produktów nie przejdzie – przekazujesz `id`, a drugi ekran sam pobiera resztę z bazy (M05) lub API (M06). Dokładnie jak `/products/5/` w Django niesie tylko `5`.

---

## 4. Powrót z wynikiem

Ekran „dodaj produkt” musi oddać nowy produkt ekranowi listy. Nie `startActivity`, tylko **launcher z callbackiem**:

`MainActivity`:

```java
import androidx.activity.result.ActivityResultLauncher;
import androidx.activity.result.contract.ActivityResultContracts;

private final ActivityResultLauncher<Intent> addProductLauncher =
        registerForActivityResult(new ActivityResultContracts.StartActivityForResult(), result -> {
            if (result.getResultCode() == RESULT_OK && result.getData() != null) {
                String name = result.getData().getStringExtra(AddProductActivity.EXTRA_NAME);
                double price = result.getData().getDoubleExtra(AddProductActivity.EXTRA_PRICE, 0);
                textLast.setText(getString(R.string.last_added, name, price));
            }
        });

// w onCreate:
buttonAdd.setOnClickListener(v -> {
    Intent intent = new Intent(this, AddProductActivity.class);
    addProductLauncher.launch(intent);
});
```

`AddProductActivity`:

```java
buttonSave.setOnClickListener(v -> {
    if (!validate()) {
        return;
    }
    Intent data = new Intent();
    data.putExtra(EXTRA_NAME, editName.getText().toString().trim());
    data.putExtra(EXTRA_PRICE, Double.parseDouble(editPrice.getText().toString().trim()));
    setResult(RESULT_OK, data);
    finish();
});

buttonCancel.setOnClickListener(v -> {
    setResult(RESULT_CANCELED);
    finish();
});
```

| Element | Co robi |
|---|---|
| `registerForActivityResult(kontrakt, callback)` | rejestruje „co zrobić, gdy wynik wróci”. **Musi być polem klasy albo w `onCreate`** – nie w listenerze, nie po `onStart`. Stąd `private final` na poziomie klasy |
| `StartActivityForResult()` | kontrakt: „uruchom Activity, oddaj mi jej wynik”. Są inne: wybór zdjęcia, prośba o uprawnienie (M08) |
| `launcher.launch(intent)` | zamiast `startActivity` |
| `result.getResultCode()` | `RESULT_OK` lub `RESULT_CANCELED` |
| `result.getData()` | intent z extras od drugiego ekranu; `null` przy anulowaniu |
| `setResult(RESULT_OK, data)` + `finish()` | w drugim ekranie: ustaw wynik i zamknij się. `finish()` niszczy Activity – `onDestroy`, wracamy do poprzedniej |

Back bez `setResult` = `RESULT_CANCELED`, `getData()` = `null`. Dlatego sprawdzasz oba.

> ⚠️ W starych tutorialach: `startActivityForResult()` + `onActivityResult()`. **Przestarzałe** (deprecated od 2020). Działa, ale Studio przekreśla. LLM-y lubią to podsuwać, bo mają tego pełno w danych – jak zobaczysz `onActivityResult`, każ przepisać na `registerForActivityResult`.

---

## 5. Toolbar i przycisk „wstecz”

Szablon *Empty Views Activity* używa motywu `NoActionBar` – nie ma paska u góry. Dodajesz go sam, bo tak masz nad nim kontrolę.

`res/layout/activity_detail.xml` – na górze LinearLayout:

```xml
<com.google.android.material.appbar.MaterialToolbar
    android:id="@+id/toolbar"
    android:layout_width="match_parent"
    android:layout_height="?attr/actionBarSize"
    android:background="?attr/colorPrimary"
    app:title="@string/title_detail"
    app:titleTextColor="?attr/colorOnPrimary" />
```

(dodaj `xmlns:app="http://schemas.android.com/apk/res-auto"` do korzenia, jeśli go nie ma). `?attr/…` to wartość z motywu – pasek dostaje kolor aplikacji i wysokość zgodną z systemem.

`DetailActivity.onCreate`, po `setContentView`:

```java
MaterialToolbar toolbar = findViewById(R.id.toolbar);
setSupportActionBar(toolbar);
if (getSupportActionBar() != null) {
    getSupportActionBar().setDisplayHomeAsUpEnabled(true);
}
```

`setDisplayHomeAsUpEnabled(true)` – strzałka „wstecz” po lewej. Żeby działała, manifest musi wiedzieć, dokąd wracać:

```xml
<activity
    android:name=".DetailActivity"
    android:exported="false"
    android:parentActivityName=".MainActivity" />
```

Teraz strzałka w pasku robi to samo, co systemowy Back. Z `parentActivityName` Android obsłuży to sam – nie piszesz kodu.

---

## 6. Menu

Trzy kropki w prawym rogu paska. Definicja w XML, obsługa w Javie.

`res/menu/menu_main.xml` (prawy klik na `res` → *New → Android Resource File*, Resource type: *Menu*):

```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">

    <item
        android:id="@+id/action_add"
        android:icon="@drawable/ic_add"
        android:title="@string/action_add"
        app:showAsAction="ifRoom" />

    <item
        android:id="@+id/action_about"
        android:title="@string/action_about"
        app:showAsAction="never" />

</menu>
```

`showAsAction`: `ifRoom` – jako ikona na pasku, jeśli jest miejsce; `never` – zawsze pod trzema kropkami; `always` – zawsze na pasku (oszczędnie, pasek jest wąski). Ikona `ic_add`: *New → Vector Asset* → szukaj „add”.

`MainActivity`:

```java
@Override
public boolean onCreateOptionsMenu(Menu menu) {
    getMenuInflater().inflate(R.menu.menu_main, menu);
    return true;
}

@Override
public boolean onOptionsItemSelected(@NonNull MenuItem item) {
    int id = item.getItemId();
    if (id == R.id.action_add) {
        addProductLauncher.launch(new Intent(this, AddProductActivity.class));
        return true;
    } else if (id == R.id.action_about) {
        Toast.makeText(this, R.string.about_text, Toast.LENGTH_LONG).show();
        return true;
    }
    return super.onOptionsItemSelected(item);
}
```

- `onCreateOptionsMenu` – system woła raz, gdy pasek powstaje. `inflate` = „zbuduj menu z tego XML-a”. Zwróć `true`, żeby menu się pokazało.
- `onOptionsItemSelected` – przy każdym kliknięciu. `return true` = obsłużone. `super` na końcu obsługuje strzałkę „wstecz” z rozdziału 5 – **nie usuwaj**.
- Wymaga `setSupportActionBar(toolbar)` w `onCreate` – bez tego menu nie ma gdzie się pokazać.

---

## 7. Intenty niejawne: zadzwoń, otwórz, udostępnij

Nie piszesz przeglądarki ani dialera. Prosisz system:

```java
// otwórz stronę w przeglądarce
Intent web = new Intent(Intent.ACTION_VIEW, Uri.parse("https://zawodowe.edu.pl"));
startActivity(web);

// dialer z wpisanym numerem (nie dzwoni – użytkownik musi nacisnąć; bez uprawnień)
Intent dial = new Intent(Intent.ACTION_DIAL, Uri.parse("tel:123456789"));
startActivity(dial);

// mapa
Intent map = new Intent(Intent.ACTION_VIEW, Uri.parse("geo:50.9,15.73?q=Jelenia+Góra"));
startActivity(map);

// udostępnij tekst – system pokaże listę aplikacji (Messenger, Gmail, notatki…)
Intent share = new Intent(Intent.ACTION_SEND);
share.setType("text/plain");
share.putExtra(Intent.EXTRA_TEXT, "Polecam: Laptop za 2999 zł");
startActivity(Intent.createChooser(share, getString(R.string.share_via)));

// e-mail
Intent mail = new Intent(Intent.ACTION_SENDTO, Uri.parse("mailto:sklep@example.com"));
mail.putExtra(Intent.EXTRA_SUBJECT, "Pytanie o produkt");
startActivity(mail);
```

| Element | Co robi |
|---|---|
| `Intent.ACTION_VIEW` | „pokaż to” – system patrzy na `Uri` (`https:`, `geo:`, `tel:`) i wybiera aplikację |
| `Intent.ACTION_DIAL` vs `ACTION_CALL` | `DIAL` otwiera dialer, `CALL` dzwoni od razu – ten drugi wymaga uprawnienia `CALL_PHONE`. Używaj `DIAL` |
| `Intent.ACTION_SEND` + `setType` | udostępnianie; typ MIME mówi, jakie aplikacje się nadają |
| `Intent.createChooser(…)` | wymuś okno wyboru nawet, gdy użytkownik ma domyślną aplikację |

Co, jeśli nikt nie umie obsłużyć (emulator bez przeglądarki, telefon bez map)? `ActivityNotFoundException` i crash. Zabezpieczenie:

```java
if (web.resolveActivity(getPackageManager()) != null) {
    startActivity(web);
} else {
    Toast.makeText(this, R.string.no_app, Toast.LENGTH_SHORT).show();
}
```

Od Androida 11 `resolveActivity` dla niektórych akcji wymaga wpisu `<queries>` w manifeście. Dla `https`, `tel`, `mailto` dodaj raz:

```xml
<manifest …>
    <queries>
        <intent>
            <action android:name="android.intent.action.VIEW" />
            <data android:scheme="https" />
        </intent>
        <intent>
            <action android:name="android.intent.action.DIAL" />
        </intent>
        <intent>
            <action android:name="android.intent.action.SENDTO" />
            <data android:scheme="mailto" />
        </intent>
    </queries>
    <application …>
```

Prostsza alternatywa: `try { startActivity(web); } catch (ActivityNotFoundException e) { Toast… }`. Na etapie nauki wystarczy.

> 💡 To jest jedna z rzeczy, które odróżniają aplikację mobilną od strony WWW. Strona może najwyżej dać link `tel:`. Aplikacja może odpalić aparat, dostać zdjęcie z powrotem, wysłać je do innej aplikacji – wszystko przez intenty. Podstawa 6.2: „programuje proste aplikacje mobilne typu … formularz, lokalizacja” – intenty niejawne to pierwsza połowa tego punktu.

---

## 8. Stos ekranów i przycisk Back

Android trzyma otwarte Activity na **stosie** (back stack). `startActivity` kładzie na wierzch, Back zdejmuje:

```text
start:           [Main]
klik "szczegóły": [Main, Detail]
klik "edytuj":    [Main, Detail, Edit]
Back:             [Main, Detail]        <- Edit: onDestroy
Back:             [Main]                <- Detail: onDestroy
Back:             []                    <- aplikacja zamknięta
```

Konsekwencje:

- `finish()` = zdejmij **mnie** ze stosu. To robi ekran „dodaj” po zapisie.
- Po `finish()` nie wywołuj nic na tej Activity – jest w drodze do `onDestroy`.
- Ekran logowania → ekran główny: po zalogowaniu `startActivity(main)` **i** `finish()`, żeby Back z głównego nie wracał do logowania.
- Jeśli otwierasz `Main` z `Detail` przez nowy intent, dostaniesz **drugą** instancję `Main` na stosie: `[Main, Detail, Main]`. Zwykle nie tego chcesz – wracaj przez `finish()` lub strzałkę z `parentActivityName`.

Przechwycenie Back (np. „na pewno wyjść bez zapisu?”):

```java
getOnBackPressedDispatcher().addCallback(this, new OnBackPressedCallback(true) {
    @Override
    public void handleOnBackPressed() {
        if (hasUnsavedChanges()) {
            showDiscardDialog();
        } else {
            finish();
        }
    }
});
```

W `onCreate`. Stary sposób `onBackPressed()` – przestarzały, jak `onActivityResult`.

---

## 9. Aplikacja: sklep – lista, szczegóły, dodawanie

Nowy projekt `ShopApp` (Empty Views Activity, Java, API 26). Trzy ekrany. Lista produktów jest na razie na sztywno w Javie – `RecyclerView` i prawdziwa lista to M04.

### 9.1 `strings.xml`

```xml
<resources>
    <string name="app_name">Sklep 4TP</string>
    <string name="title_detail">Szczegóły</string>
    <string name="title_add">Nowy produkt</string>
    <string name="button_laptop">Laptop – 2999 zł</string>
    <string name="button_mouse">Mysz – 49 zł</string>
    <string name="action_add">Dodaj</string>
    <string name="action_about">O aplikacji</string>
    <string name="about_text">Sklep 4TP, wersja 0.1</string>
    <string name="last_added">Ostatnio dodano: %1$s (%2$.2f zł)</string>
    <string name="price_format">Cena: %.2f zł</string>
    <string name="available_yes">Dostępny</string>
    <string name="available_no">Niedostępny</string>
    <string name="hint_name">Nazwa</string>
    <string name="hint_price">Cena</string>
    <string name="button_save">Zapisz</string>
    <string name="button_cancel">Anuluj</string>
    <string name="button_share">Udostępnij</string>
    <string name="button_call">Zadzwoń do sklepu</string>
    <string name="share_via">Udostępnij przez</string>
    <string name="share_text">Polecam: %1$s za %2$.2f zł</string>
    <string name="error_required">Pole wymagane</string>
    <string name="no_app">Brak aplikacji do obsługi</string>
</resources>
```

`%1$s`, `%2$.2f` – numerowane argumenty formatowania. Przy tłumaczeniu kolejność słów może się zmienić, a numery mówią, który argument gdzie.

### 9.2 Manifest

```xml
<application …>
    <activity
        android:name=".AddProductActivity"
        android:exported="false"
        android:parentActivityName=".MainActivity" />
    <activity
        android:name=".DetailActivity"
        android:exported="false"
        android:parentActivityName=".MainActivity" />
    <activity
        android:name=".MainActivity"
        android:exported="true">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>
</application>
```

### 9.3 `activity_main.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <com.google.android.material.appbar.MaterialToolbar
        android:id="@+id/toolbar"
        android:layout_width="match_parent"
        android:layout_height="?attr/actionBarSize"
        android:background="?attr/colorPrimary"
        app:title="@string/app_name"
        app:titleTextColor="?attr/colorOnPrimary" />

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="16dp">

        <Button
            android:id="@+id/button_laptop"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="@string/button_laptop" />

        <Button
            android:id="@+id/button_mouse"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:text="@string/button_mouse" />

        <TextView
            android:id="@+id/text_last"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="24dp"
            android:textSize="16sp" />
    </LinearLayout>

</LinearLayout>
```

### 9.4 `MainActivity.java`

```java
package pl.edu._4tp.shopapp;

import android.content.Intent;
import android.os.Bundle;
import android.view.Menu;
import android.view.MenuItem;
import android.widget.TextView;
import android.widget.Toast;

import androidx.activity.result.ActivityResultLauncher;
import androidx.activity.result.contract.ActivityResultContracts;
import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;

import com.google.android.material.appbar.MaterialToolbar;

public class MainActivity extends AppCompatActivity {

    private TextView textLast;

    private final ActivityResultLauncher<Intent> addProductLauncher =
            registerForActivityResult(new ActivityResultContracts.StartActivityForResult(), result -> {
                if (result.getResultCode() == RESULT_OK && result.getData() != null) {
                    String name = result.getData().getStringExtra(AddProductActivity.EXTRA_NAME);
                    double price = result.getData().getDoubleExtra(AddProductActivity.EXTRA_PRICE, 0);
                    textLast.setText(getString(R.string.last_added, name, price));
                }
            });

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        MaterialToolbar toolbar = findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);

        textLast = findViewById(R.id.text_last);

        findViewById(R.id.button_laptop).setOnClickListener(v -> openDetail("Laptop", 2999.0, true));
        findViewById(R.id.button_mouse).setOnClickListener(v -> openDetail("Mysz", 49.0, false));
    }

    private void openDetail(String name, double price, boolean available) {
        Intent intent = new Intent(this, DetailActivity.class);
        intent.putExtra(DetailActivity.EXTRA_NAME, name);
        intent.putExtra(DetailActivity.EXTRA_PRICE, price);
        intent.putExtra(DetailActivity.EXTRA_AVAILABLE, available);
        startActivity(intent);
    }

    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        getMenuInflater().inflate(R.menu.menu_main, menu);
        return true;
    }

    @Override
    public boolean onOptionsItemSelected(@NonNull MenuItem item) {
        int id = item.getItemId();
        if (id == R.id.action_add) {
            addProductLauncher.launch(new Intent(this, AddProductActivity.class));
            return true;
        } else if (id == R.id.action_about) {
            Toast.makeText(this, R.string.about_text, Toast.LENGTH_LONG).show();
            return true;
        }
        return super.onOptionsItemSelected(item);
    }
}
```

### 9.5 `activity_detail.xml` i `DetailActivity.java`

Layout: Toolbar + trzy `TextView` (`text_name`, `text_price`, `text_available`) + dwa przyciski (`button_share`, `button_call`).

```java
package pl.edu._4tp.shopapp;

import android.content.ActivityNotFoundException;
import android.content.Intent;
import android.net.Uri;
import android.os.Bundle;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

import com.google.android.material.appbar.MaterialToolbar;

public class DetailActivity extends AppCompatActivity {

    public static final String EXTRA_NAME = "pl.edu._4tp.shopapp.EXTRA_NAME";
    public static final String EXTRA_PRICE = "pl.edu._4tp.shopapp.EXTRA_PRICE";
    public static final String EXTRA_AVAILABLE = "pl.edu._4tp.shopapp.EXTRA_AVAILABLE";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_detail);

        MaterialToolbar toolbar = findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);
        if (getSupportActionBar() != null) {
            getSupportActionBar().setDisplayHomeAsUpEnabled(true);
        }

        Intent intent = getIntent();
        String name = intent.getStringExtra(EXTRA_NAME);
        double price = intent.getDoubleExtra(EXTRA_PRICE, 0.0);
        boolean available = intent.getBooleanExtra(EXTRA_AVAILABLE, false);

        TextView textName = findViewById(R.id.text_name);
        TextView textPrice = findViewById(R.id.text_price);
        TextView textAvailable = findViewById(R.id.text_available);

        textName.setText(name);
        textPrice.setText(getString(R.string.price_format, price));
        textAvailable.setText(available ? R.string.available_yes : R.string.available_no);

        findViewById(R.id.button_share).setOnClickListener(v -> {
            Intent share = new Intent(Intent.ACTION_SEND);
            share.setType("text/plain");
            share.putExtra(Intent.EXTRA_TEXT, getString(R.string.share_text, name, price));
            startActivity(Intent.createChooser(share, getString(R.string.share_via)));
        });

        findViewById(R.id.button_call).setOnClickListener(v -> {
            Intent dial = new Intent(Intent.ACTION_DIAL, Uri.parse("tel:757000000"));
            try {
                startActivity(dial);
            } catch (ActivityNotFoundException e) {
                Toast.makeText(this, R.string.no_app, Toast.LENGTH_SHORT).show();
            }
        });
    }
}
```

### 9.6 `activity_add_product.xml` i `AddProductActivity.java`

Layout: Toolbar + `EditText` `edit_name` (`inputType="text"`), `EditText` `edit_price` (`numberDecimal`), poziomy LinearLayout z `button_save` i `button_cancel`.

```java
package pl.edu._4tp.shopapp;

import android.content.Intent;
import android.os.Bundle;
import android.widget.EditText;

import androidx.appcompat.app.AppCompatActivity;

import com.google.android.material.appbar.MaterialToolbar;

public class AddProductActivity extends AppCompatActivity {

    public static final String EXTRA_NAME = "pl.edu._4tp.shopapp.ADD_NAME";
    public static final String EXTRA_PRICE = "pl.edu._4tp.shopapp.ADD_PRICE";

    private EditText editName;
    private EditText editPrice;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_add_product);

        MaterialToolbar toolbar = findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);
        if (getSupportActionBar() != null) {
            getSupportActionBar().setDisplayHomeAsUpEnabled(true);
        }

        editName = findViewById(R.id.edit_name);
        editPrice = findViewById(R.id.edit_price);

        findViewById(R.id.button_save).setOnClickListener(v -> {
            if (!validate()) {
                return;
            }
            Intent data = new Intent();
            data.putExtra(EXTRA_NAME, editName.getText().toString().trim());
            data.putExtra(EXTRA_PRICE, Double.parseDouble(editPrice.getText().toString().trim()));
            setResult(RESULT_OK, data);
            finish();
        });

        findViewById(R.id.button_cancel).setOnClickListener(v -> {
            setResult(RESULT_CANCELED);
            finish();
        });
    }

    private boolean validate() {
        boolean valid = true;
        if (editName.getText().toString().trim().isEmpty()) {
            editName.setError(getString(R.string.error_required));
            valid = false;
        }
        if (editPrice.getText().toString().trim().isEmpty()) {
            editPrice.setError(getString(R.string.error_required));
            valid = false;
        }
        return valid;
    }
}
```

Przepływ: `Main` → (przycisk) → `Detail` z extras → Back. `Main` → (menu „Dodaj”) → `AddProduct` → „Zapisz” → wynik wraca do `Main`, tekst „Ostatnio dodano”. `Detail` → „Udostępnij” → okno systemowe. `Detail` → strzałka w pasku → `Main` dzięki `parentActivityName`.

Obróć `Main` po dodaniu produktu – „Ostatnio dodano” znika. Wiesz już dlaczego i wiesz, co z tym zrobić (M02, rozdział 7). Zadanie 6.

---

## 10. Najczęstsze problemy

| Objaw | Przyczyna i rozwiązanie |
|---|---|
| `ActivityNotFoundException: Unable to find explicit activity class` | brak `<activity>` w manifeście |
| `getStringExtra` zwraca `null` | inny klucz w `put` i `get` – użyj stałych z klasy odbiorcy |
| `getDoubleExtra` zwraca `0.0`, choć wysłałeś | wysłałeś `int` albo `float`; typ musi się zgadzać |
| `IllegalStateException: ... register ... before they are STARTED` | `registerForActivityResult` wywołane za późno – ma być polem klasy albo w `onCreate` |
| callback launchera nie odpala | drugi ekran nie wywołał `setResult` przed `finish()`, albo Back = `RESULT_CANCELED` |
| `onActivityResult` przekreślone | przestarzałe – `registerForActivityResult` |
| menu nie pokazuje się | brak `setSupportActionBar(toolbar)` lub `onCreateOptionsMenu` zwraca `false` |
| `This Activity already has an action bar` | motyw nie jest `NoActionBar`, a dodałeś Toolbar. Zmień rodzica w `themes.xml` na `...NoActionBar` |
| strzałka „wstecz” w pasku nie działa | brak `parentActivityName` w manifeście, albo nadpisałeś `onOptionsItemSelected` bez `return super...` |
| `ActivityNotFoundException` przy intencie niejawnym | emulator bez przeglądarki/dialera – `try/catch` lub `resolveActivity` + `<queries>` |
| udostępnianie pokazuje pustą listę | brak `setType("text/plain")` |
| Back wraca do ekranu logowania | po `startActivity(main)` brakuje `finish()` |
| na stosie dwa razy `Main` | otworzyłeś `Main` nowym intentem zamiast wrócić przez `finish()` |
| `TransactionTooLargeException` | za dużo danych w extras – przekaż `id`, nie całą listę |

---

## 11. Zadania

### Zadanie 1: Drugi ekran

W `HelloApp` lub `BmiApp` dodaj `InfoActivity` przez kreator. Przycisk na głównym otwiera ją. Sprawdź wpis w manifeście. Usuń go ręcznie, uruchom, przeczytaj wyjątek w Logcat, przywróć.

### Zadanie 2: Extras

Z BMI: po obliczeniu przycisk „Szczegóły” otwiera ekran z wynikiem, kategorią i wpisanymi danymi – przez extras ze stałymi w klasie odbiorcy. Celowo zmień typ przy odczycie (`getIntExtra` zamiast `getDoubleExtra`) i zobacz, co dostaniesz.

### Zadanie 3: Wynik

Ekran ustawień BMI: `RadioGroup` z jednostkami, „Zapisz” zwraca wybór przez `setResult`. Główny ekran reaguje w callbacku launchera (zmienia `hint` pól). Anuluj/Back – nic się nie zmienia.

### Zadanie 4: Toolbar i menu

Toolbar na każdym ekranie, strzałka „wstecz” przez `parentActivityName`. Menu na głównym: minimum dwie pozycje, jedna jako ikona (`ifRoom`), jedna pod kropkami. Zrzut ekranu z rozwiniętym menu do README.

### Zadanie 5: Intenty niejawne

Ekran „Kontakt” w Twojej domenie: przyciski „Strona WWW”, „Zadzwoń”, „E-mail”, „Mapa”, „Udostępnij”. Każdy z `try/catch` na `ActivityNotFoundException`. Przetestuj na emulatorze (część nie zadziała – to jest test) i na telefonie.

### Zadanie 6: Stan

W `ShopApp` z rozdziału 9: „Ostatnio dodano” ma przetrwać obrót. `onSaveInstanceState` z M02.

### Zadanie 7: Stos

Dodaj do `ShopApp` ekran `SplashActivity` jako startowy (`LAUNCHER`): pokazuje logo 2 sekundy (`new Handler(Looper.getMainLooper()).postDelayed(...)`), potem otwiera `Main` i wywołuje `finish()`. Sprawdź, że Back z `Main` zamyka aplikację, a nie wraca do splasha. Potem usuń `finish()` i zobacz różnicę.

### Zadanie 8: Back z potwierdzeniem

W `AddProductActivity`: jeśli użytkownik coś wpisał i naciska Back, `OnBackPressedCallback` pokazuje Toast „Masz niezapisane zmiany” (dialog w M04). Jeśli pola puste – zamyka normalnie.

### Zadanie 9: Repo

Commity: `feat: add detail screen with extras`, `feat: add product form returning result`, `feat: add toolbar and options menu`, `feat: add share and dial intents`. README: diagram przepływu ekranów (strzałki: który ekran otwiera który, co przekazuje, co zwraca).

---

## 12. Pytania kontrolne

Sprawdź, czy opanowałeś materiał. Odpowiedz sobie sam, bez zaglądania.

1. Co to jest `Intent`? Czym różni się jawny od niejawnego? Podaj przykład każdego.
2. Co musi być w manifeście dla każdej Activity i co się stanie bez tego?
3. `exported="true"` vs `"false"` – który ekran ma `true` i dlaczego tylko on?
4. Po `startActivity` – co się dzieje z poprzednią Activity? Które metody cyklu życia lecą?
5. Dlaczego klucze extras są stałymi w klasie **odbiorcy**, a nie nadawcy?
6. `putExtra("x", 5)` i `getDoubleExtra("x", 0)` – co dostaniesz i dlaczego nie będzie błędu?
7. Jak przekazać cały obiekt przez intent? Jakie są dwie drogi i dlaczego lepiej przekazać `id`?
8. `startActivity` vs `launcher.launch` – kiedy które?
9. Gdzie wolno wywołać `registerForActivityResult` i dlaczego nie w listenerze?
10. Co robi `setResult(RESULT_OK, data)` + `finish()`? Co dostanie nadawca, gdy użytkownik naciśnie Back zamiast „Zapisz”?
11. Dlaczego nie `startActivityForResult`? Jak reagujesz, gdy LLM Ci je podsunie?
12. Dlaczego szablon nie ma paska u góry i jak go dodajesz? Jakie trzy rzeczy są potrzebne, żeby strzałka „wstecz” działała?
13. `onCreateOptionsMenu` vs `onOptionsItemSelected` – kiedy każde jest wywoływane? Po co `return super...` na końcu?
14. `showAsAction`: `ifRoom`, `never`, `always` – różnica?
15. `ACTION_DIAL` vs `ACTION_CALL` – który i dlaczego?
16. Co się stanie, gdy żadna aplikacja nie obsłuży intentu niejawnego? Dwa sposoby zabezpieczenia.
17. Jak działa back stack? Narysuj stos po: start → szczegóły → edycja → Back → Back.
18. Ekran logowania → główny: dlaczego `finish()` po `startActivity`? Co bez niego?
19. `OnBackPressedCallback` – do czego? Czym zastępuje?
20. Otwórz swój `ShopApp`: wskaż każdy intent w kodzie, powiedz, czy jawny czy niejawny, co niesie i kto go obsługuje.
