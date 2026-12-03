# Android – listy: RecyclerView, model, dialogi

**Programowanie aplikacji mobilnych | klasa 4 | materiał M04**

W M03 lista produktów to były dwa przyciski na sztywno. Dziś prawdziwa lista: klasa `Product`, `RecyclerView` z adapterem, kliknięcie elementu otwiera szczegóły, długie przytrzymanie usuwa po potwierdzeniu, „Dodaj” dokłada na żywo. Po drodze programowanie obiektowe z pierwszego semestru – bo bez porządnej klasy modelu lista nie ma na czym stać.

---

## Spis treści

1. Klasa modelu: Product
2. Repozytorium – dane w jednym miejscu
3. RecyclerView – dlaczego nie ListView
4. Layout elementu listy
5. Adapter i ViewHolder
6. Podpięcie listy w Activity
7. Kliknięcie elementu
8. Obiekt przez intent: Serializable
9. Dialogi: AlertDialog
10. Dodawanie i usuwanie na żywo
11. Gdzie tu jest MVC
12. Najczęstsze problemy
13. Zadania
14. Pytania kontrolne

---

## 1. Klasa modelu: Product

Do tej pory produkt to były trzy luźne zmienne: `name`, `price`, `available`. Przekazywane osobno, w trzech `putExtra`. Przy pięciu polach i dziesięciu ekranach to się rozsypie. Produkt ma być **obiektem**.

Nowy pakiet: prawy klik na `pl.edu._4tp.shopapp` → *New → Package* → `model`. W nim klasa `Product`:

```java
package pl.edu._4tp.shopapp.model;

import java.io.Serializable;
import java.util.Objects;

public class Product implements Serializable {

    private final long id;
    private String name;
    private double price;
    private String category;
    private boolean available;

    public Product(long id, String name, double price, String category, boolean available) {
        this.id = id;
        this.name = name;
        this.price = price;
        this.category = category;
        this.available = available;
    }

    public long getId() { return id; }
    public String getName() { return name; }
    public double getPrice() { return price; }
    public String getCategory() { return category; }
    public boolean isAvailable() { return available; }

    public void setName(String name) { this.name = name; }
    public void setPrice(double price) { this.price = price; }
    public void setCategory(String category) { this.category = category; }
    public void setAvailable(boolean available) { this.available = available; }

    public double getGrossPrice() {
        return Math.round(price * 1.23 * 100) / 100.0;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Product)) return false;
        return id == ((Product) o).id;
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }

    @Override
    public String toString() {
        return name + " (" + price + " zł)";
    }
}
```

To jest klasa z programowania obiektowego, którą znasz – i dokładnie odpowiednik `class Product(models.Model)` z Django 12, tylko bez bazy pod spodem:

| Element | Po co | Odpowiednik w Django |
|---|---|---|
| `private` pola + gettery/settery | **hermetyzacja**: nikt z zewnątrz nie wpisze ujemnej ceny bez przejścia przez setter (w zadaniu 2 dodasz tam walidację) | pola modelu |
| `final long id` | identyfikator nie zmienia się po utworzeniu | `pk` |
| `isAvailable()` zamiast `getAvailable()` | konwencja Javy dla `boolean` | – |
| `getGrossPrice()` | **logika w modelu**, nie w Activity ani w adapterze | `gross_price()` |
| `equals` / `hashCode` po `id` | dwa obiekty z tym samym `id` to ten sam produkt – potrzebne przy `list.remove(product)` i `indexOf` | Django robi to samo po `pk` |
| `toString` | debugowanie, `Log.d(TAG, product.toString())` | `__str__` |
| `implements Serializable` | obiekt da się włożyć do intentu – rozdział 8 | – |

Studio wygeneruje gettery, settery, `equals`, `toString` za Ciebie: *Alt + Insert* (albo prawy klik → *Generate*). Ale masz wiedzieć, co generuje.

---

## 2. Repozytorium – dane w jednym miejscu

Lista produktów nie może leżeć w `MainActivity` jako pole – Activity ginie przy obrocie (M02), a `DetailActivity` też musi ją widzieć. Potrzebny jest obiekt, który żyje dłużej niż ekran i jest jeden dla całej aplikacji.

Pakiet `data`, klasa `ProductRepository`:

```java
package pl.edu._4tp.shopapp.data;

import java.util.ArrayList;
import java.util.List;

import pl.edu._4tp.shopapp.model.Product;

public class ProductRepository {

    private static ProductRepository instance;

    private final List<Product> products = new ArrayList<>();
    private long nextId = 1;

    private ProductRepository() {
        add("Laptop", 2999, "Laptopy", true);
        add("Mysz", 49, "Akcesoria", false);
        add("Klawiatura", 199, "Akcesoria", true);
        add("Monitor 27\"", 899, "Monitory", true);
    }

    public static ProductRepository getInstance() {
        if (instance == null) {
            instance = new ProductRepository();
        }
        return instance;
    }

    public List<Product> getAll() {
        return new ArrayList<>(products);
    }

    public Product getById(long id) {
        for (Product p : products) {
            if (p.getId() == id) {
                return p;
            }
        }
        return null;
    }

    public Product add(String name, double price, String category, boolean available) {
        Product product = new Product(nextId++, name, price, category, available);
        products.add(product);
        return product;
    }

    public boolean remove(long id) {
        return products.removeIf(p -> p.getId() == id);
    }
}
```

| Element | Po co |
|---|---|
| `private static instance` + `getInstance()` + prywatny konstruktor | **Singleton** – jeden egzemplarz na całą aplikację. Wzorzec z podstawy (3.8). Każdy ekran woła `ProductRepository.getInstance()` i dostaje **tę samą** listę |
| `getAll()` zwraca **kopię** | nikt z zewnątrz nie zmodyfikuje wewnętrznej listy bez `add`/`remove`. Hermetyzacja na poziomie kolekcji |
| `nextId++` | symulacja autoinkrementu z bazy |
| `removeIf` | Java 8+, lambda |

W M05 ta sama klasa dostanie pod spodem bazę Room i **żaden ekran nie zauważy różnicy** – bo ekrany rozmawiają z repozytorium, nie z listą. To jest ten sam ruch, co przejście ze słowników na `models.Model` w Django: szablony nie zmieniły się, bo nie wiedziały, skąd są dane.

> ⚠️ Singleton w pamięci ginie, gdy system ubije proces aplikacji (nie Activity – cały proces). Dane testowe wrócą z konstruktora. Na etapie nauki w porządku; dane na stałe to M05.

---

## 3. RecyclerView – dlaczego nie ListView

Lista 1000 produktów. Na ekranie mieści się 10. Naiwne podejście: utwórz 1000 widoków. Telefon pada.

**`RecyclerView`** tworzy tyle widoków, ile widać (plus kilka zapasowych), a gdy przewijasz, **recyklinguje**: widok, który wyjechał górą, dostaje dane elementu, który wjeżdża dołem. Dziesięć widoków obsługuje tysiąc elementów.

Stary `ListView` robił to gorzej i zniknął z tutoriali po 2015. Jak LLM podsunie Ci `ListView` albo `ArrayAdapter` – każ przepisać na `RecyclerView`.

Trzy klasy, które musisz znać:

| Klasa | Rola |
|---|---|
| `RecyclerView` | widget w layoucie – pojemnik, który przewija |
| `LayoutManager` | jak układać: w pionie (`LinearLayoutManager`), w siatce (`GridLayoutManager`), poziomo |
| `Adapter` | **most** między listą danych a widokami: „ile elementów?”, „zrób nowy widok”, „wypełnij widok danymi elementu nr N” |
| `ViewHolder` | pudełko trzymające odnośniki do widgetów jednego wiersza (żeby nie robić `findViewById` przy każdym przewinięciu) |

Zależność: szablon *Empty Views Activity* dodaje bibliotekę Material, która ciągnie `RecyclerView`. Jeśli `RecyclerView` jest na czerwono – w `app/build.gradle.kts` dopisz `implementation("androidx.recyclerview:recyclerview:1.4.0")` i *Sync*.

---

## 4. Layout elementu listy

Jeden wiersz listy = osobny plik XML. `res/layout/item_product.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:padding="16dp"
    android:background="?attr/selectableItemBackground"
    android:clickable="true"
    android:focusable="true">

    <LinearLayout
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:orientation="vertical">

        <TextView
            android:id="@+id/text_name"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:textSize="18sp"
            android:textStyle="bold" />

        <TextView
            android:id="@+id/text_category"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:textSize="14sp" />
    </LinearLayout>

    <TextView
        android:id="@+id/text_price"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center_vertical"
        android:textSize="16sp" />

</LinearLayout>
```

- `layout_height="wrap_content"` na korzeniu – **nie** `match_parent`, inaczej jeden wiersz zajmie cały ekran. Najczęstszy błąd przy pierwszym RecyclerView.
- `selectableItemBackground` + `clickable` + `focusable` – efekt dotknięcia (ripple). Bez tego klik działa, ale nic nie widać.
- Nazwa pliku `item_…` – konwencja: `activity_` dla ekranów, `item_` dla wierszy, `dialog_` dla dialogów.

Bez `android:text` – tekst wstawi adapter. Podgląd w *Design* będzie pusty; dla podglądu użyj `tools:text="Laptop"` (nie trafia do aplikacji).

---

## 5. Adapter i ViewHolder

Pakiet `ui` (albo zostaw w głównym), klasa `ProductAdapter`:

```java
package pl.edu._4tp.shopapp.ui;

import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.TextView;

import androidx.annotation.NonNull;
import androidx.recyclerview.widget.RecyclerView;

import java.util.ArrayList;
import java.util.List;

import pl.edu._4tp.shopapp.R;
import pl.edu._4tp.shopapp.model.Product;

public class ProductAdapter extends RecyclerView.Adapter<ProductAdapter.ProductViewHolder> {

    public interface OnProductClickListener {
        void onProductClick(Product product);
        void onProductLongClick(Product product);
    }

    private final List<Product> products = new ArrayList<>();
    private final OnProductClickListener listener;

    public ProductAdapter(OnProductClickListener listener) {
        this.listener = listener;
    }

    public void setProducts(List<Product> newProducts) {
        products.clear();
        products.addAll(newProducts);
        notifyDataSetChanged();
    }

    public void addProduct(Product product) {
        products.add(product);
        notifyItemInserted(products.size() - 1);
    }

    public void removeProduct(Product product) {
        int position = products.indexOf(product);
        if (position != -1) {
            products.remove(position);
            notifyItemRemoved(position);
        }
    }

    @NonNull
    @Override
    public ProductViewHolder onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(parent.getContext())
                .inflate(R.layout.item_product, parent, false);
        return new ProductViewHolder(view);
    }

    @Override
    public void onBindViewHolder(@NonNull ProductViewHolder holder, int position) {
        holder.bind(products.get(position));
    }

    @Override
    public int getItemCount() {
        return products.size();
    }

    class ProductViewHolder extends RecyclerView.ViewHolder {

        private final TextView textName;
        private final TextView textCategory;
        private final TextView textPrice;

        ProductViewHolder(@NonNull View itemView) {
            super(itemView);
            textName = itemView.findViewById(R.id.text_name);
            textCategory = itemView.findViewById(R.id.text_category);
            textPrice = itemView.findViewById(R.id.text_price);

            itemView.setOnClickListener(v -> {
                int position = getBindingAdapterPosition();
                if (position != RecyclerView.NO_POSITION) {
                    listener.onProductClick(products.get(position));
                }
            });
            itemView.setOnLongClickListener(v -> {
                int position = getBindingAdapterPosition();
                if (position != RecyclerView.NO_POSITION) {
                    listener.onProductLongClick(products.get(position));
                }
                return true;
            });
        }

        void bind(Product product) {
            textName.setText(product.getName());
            textCategory.setText(product.getCategory());
            textPrice.setText(itemView.getContext().getString(R.string.price_short, product.getPrice()));
            textName.setAlpha(product.isAvailable() ? 1f : 0.5f);
        }
    }
}
```

Dużo kodu. Rozbierz na części:

| Element | Co robi |
|---|---|
| `extends RecyclerView.Adapter<ProductViewHolder>` | klasa generyczna – mówisz, jakiego ViewHoldera używasz |
| `interface OnProductClickListener` | **kontrakt**: adapter nie wie, co zrobić po kliknięciu. Zgłasza „kliknięto ten produkt”, Activity decyduje. Adapter nie otwiera ekranów – nie jego rola |
| `onCreateViewHolder` | „zrób nowy wiersz”. `inflate(R.layout.item_product, parent, false)` – zbuduj widok z XML. `false` = nie doczepiaj jeszcze do rodzica, RecyclerView zrobi to sam. Wywoływane **tylko tyle razy, ile wierszy mieści się na ekranie** |
| `onBindViewHolder` | „wypełnij ten wiersz danymi elementu `position`”. Wywoływane **przy każdym przewinięciu** – ma być szybkie, żadnych `findViewById` |
| `getItemCount` | ile elementów. RecyclerView pyta o to ciągle |
| `ProductViewHolder` | trzyma odnośniki do widgetów wiersza; `findViewById` raz, w konstruktorze. Klasa wewnętrzna – ma dostęp do `products` i `listener` |
| `bind(product)` | cała logika wypełniania w jednym miejscu |
| `getBindingAdapterPosition()` | pozycja **w momencie kliknięcia**, nie w momencie bindowania – bo wiersz mógł zostać zrecyklingowany. `NO_POSITION` = wiersz w trakcie usuwania |
| `notifyItemInserted(pos)` / `notifyItemRemoved(pos)` | „zmieniło się to jedno miejsce” – RecyclerView animuje wjazd/wyjazd. `notifyDataSetChanged()` = „zmieniło się wszystko, przerysuj” – działa, ale bez animacji i wolniej. Używaj tylko przy podmianie całej listy |

Przepływ przy przewijaniu w dół o jeden element: wiersz nr 0 wyjeżdża górą → RecyclerView go nie niszczy, tylko woła `onBindViewHolder(holder, 10)` → ten sam `holder` dostaje dane elementu 10 i wjeżdża dołem. `onCreateViewHolder` nie jest wołane. To jest recykling.

---

## 6. Podpięcie listy w Activity

`activity_main.xml` – zamiast przycisków:

```xml
<androidx.recyclerview.widget.RecyclerView
    android:id="@+id/recycler_products"
    android:layout_width="match_parent"
    android:layout_height="0dp"
    android:layout_weight="1"
    app:layoutManager="androidx.recyclerview.widget.LinearLayoutManager"
    tools:listitem="@layout/item_product" />
```

- `layout_height="0dp"` + `weight="1"` – zajmij całą resztę pod Toolbarem (w pionowym LinearLayout).
- `app:layoutManager` w XML – alternatywnie `recycler.setLayoutManager(new LinearLayoutManager(this))` w Javie. Jedno z dwóch.
- `tools:listitem` – podgląd w *Design* pokaże wiersze z `item_product`.

`MainActivity`:

```java
public class MainActivity extends AppCompatActivity implements ProductAdapter.OnProductClickListener {

    private ProductRepository repository;
    private ProductAdapter adapter;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        MaterialToolbar toolbar = findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);

        repository = ProductRepository.getInstance();
        adapter = new ProductAdapter(this);

        RecyclerView recycler = findViewById(R.id.recycler_products);
        recycler.setAdapter(adapter);
        adapter.setProducts(repository.getAll());
    }

    @Override
    public void onProductClick(Product product) {
        // rozdział 7
    }

    @Override
    public void onProductLongClick(Product product) {
        // rozdział 9
    }
}
```

`implements ProductAdapter.OnProductClickListener` – Activity **jest** słuchaczem, więc przekazujesz `this`. Kompilator wymusi obie metody. Uruchom: cztery produkty z repozytorium na liście, przewijanie działa, dotknięcie daje ripple.

Zrób 200 produktów w pętli w konstruktorze repozytorium. Dodaj `Log.d` w `onCreateViewHolder` i `onBindViewHolder`. Przewiń całą listę i policz w Logcat: `create` kilkanaście razy, `bind` dwieście. To jest dowód na recykling.

---

## 7. Kliknięcie elementu

```java
@Override
public void onProductClick(Product product) {
    Intent intent = new Intent(this, DetailActivity.class);
    intent.putExtra(DetailActivity.EXTRA_PRODUCT_ID, product.getId());
    startActivity(intent);
}
```

Przekazujemy **`id`**, nie trzy pola. `DetailActivity` pyta repozytorium:

```java
public static final String EXTRA_PRODUCT_ID = "pl.edu._4tp.shopapp.PRODUCT_ID";

// w onCreate:
long productId = getIntent().getLongExtra(EXTRA_PRODUCT_ID, -1);
Product product = ProductRepository.getInstance().getById(productId);
if (product == null) {
    Toast.makeText(this, R.string.product_not_found, Toast.LENGTH_SHORT).show();
    finish();
    return;
}
textName.setText(product.getName());
textPrice.setText(getString(R.string.price_format, product.getPrice()));
textGross.setText(getString(R.string.gross_format, product.getGrossPrice()));
```

To jest wzorzec, który zostanie z Tobą do końca: **ekran dostaje identyfikator, dane pobiera sam**. `/products/5/` w Django, `product_id` w intencie tutaj, `GET /api/products/5/` w M06. Ekran szczegółów nie zależy od tego, kto go otworzył i co wiedział.

`if (product == null) { …; finish(); return; }` – obrona przed złym `id` (ktoś usunął produkt w międzyczasie). Odpowiednik `get_object_or_404`.

---

## 8. Obiekt przez intent: Serializable

Czasem nie ma repozytorium – np. ekran edycji dostaje produkt, zmienia go i oddaje nowy. Wtedy cały obiekt w intencie:

```java
// nadawca
intent.putExtra(EditActivity.EXTRA_PRODUCT, product);   // Product implements Serializable

// odbiorca
Product product = (Product) getIntent().getSerializableExtra(EXTRA_PRODUCT);
```

Od API 33 jest wersja z typem: `getSerializableExtra(EXTRA_PRODUCT, Product.class)` – bez rzutowania. Przy `minSdk 26` używaj starej z rzutowaniem; Studio pokaże, że jest *deprecated* na nowszych API – to ostrzeżenie, nie błąd.

`Serializable` vs `Parcelable`:

| | `Serializable` | `Parcelable` |
|---|---|---|
| ile kodu | `implements Serializable` | ok. 30 linii: `writeToParcel`, `CREATOR`, konstruktor z `Parcel` |
| szybkość | wolny (refleksja) | szybki (ręczna serializacja) |
| kiedy | nauka, małe obiekty, rzadkie przekazania | produkcja, listy, częste przekazania |

Na ten rok `Serializable` wystarczy. `Parcelable` Studio wygeneruje wtyczką, gdy będzie potrzebny. **Ważne**: obiekt w intencie to **kopia**. Zmiana w `EditActivity` nie zmieni obiektu w repozytorium – trzeba oddać z powrotem (`setResult`) i zaktualizować. Dlatego `id` + repozytorium jest prostsze, gdy repozytorium jest.

---

## 9. Dialogi: AlertDialog

Potwierdzenie usunięcia. Nie nowy ekran – okienko na wierzchu:

```java
import androidx.appcompat.app.AlertDialog;

private void confirmDelete(Product product) {
    new AlertDialog.Builder(this)
            .setTitle(R.string.delete_title)
            .setMessage(getString(R.string.delete_message, product.getName()))
            .setPositiveButton(R.string.delete_confirm, (dialog, which) -> {
                repository.remove(product.getId());
                adapter.removeProduct(product);
            })
            .setNegativeButton(R.string.cancel, null)
            .show();
}
```

| Element | Co robi |
|---|---|
| `AlertDialog.Builder(this)` | **Builder** – kolejny wzorzec projektowy: składasz obiekt łańcuchem wywołań, `show()` na końcu buduje i pokazuje |
| `setPositiveButton(tekst, listener)` | prawy przycisk, akcja „tak” |
| `setNegativeButton(tekst, null)` | `null` = tylko zamknij |
| `(dialog, which)` | lambda z dwoma argumentami – `which` to który przycisk, zwykle niepotrzebne |
| import z `androidx.appcompat.app` | **nie** `android.app.AlertDialog` – tamten wygląda jak z 2012 i nie respektuje motywu |

Dialog nie blokuje kodu – `show()` wraca natychmiast, a lambda wykona się, gdy użytkownik kliknie. Nie pisz kodu „po dialogu” pod `show()`, bo wykona się przed odpowiedzią.

Inne warianty: `setItems(tablica, listener)` – lista do wyboru; `setSingleChoiceItems` – radio; `setView(layout)` – własny layout w dialogu (np. pole tekstowe „zmień nazwę”). Pokazywanie dialogu przy obrocie ekranu ma pułapki (dialog znika) – pełne rozwiązanie to `DialogFragment`, nie dziś.

```java
@Override
public void onProductLongClick(Product product) {
    confirmDelete(product);
}
```

---

## 10. Dodawanie i usuwanie na żywo

Launcher z M03, ale wynik idzie do repozytorium i adaptera:

```java
private final ActivityResultLauncher<Intent> addProductLauncher =
        registerForActivityResult(new ActivityResultContracts.StartActivityForResult(), result -> {
            if (result.getResultCode() == RESULT_OK && result.getData() != null) {
                Intent data = result.getData();
                Product product = repository.add(
                        data.getStringExtra(AddProductActivity.EXTRA_NAME),
                        data.getDoubleExtra(AddProductActivity.EXTRA_PRICE, 0),
                        data.getStringExtra(AddProductActivity.EXTRA_CATEGORY),
                        true);
                adapter.addProduct(product);
                Snackbar.make(findViewById(R.id.main), getString(R.string.added, product.getName()), Snackbar.LENGTH_SHORT).show();
            }
        });
```

Kolejność ma znaczenie: **najpierw repozytorium, potem adapter**. Repozytorium to źródło prawdy; adapter to widok tego źródła. Jeśli zaktualizujesz tylko adapter, po obrocie (`setProducts(repository.getAll())` w `onCreate`) produkt zniknie.

`Snackbar` zamiast `Toast`: pasek na dole, pasuje do motywu, może mieć przycisk akcji („Cofnij”). Z biblioteki Material: `com.google.android.material.snackbar.Snackbar`. Pierwszy argument – dowolny widok z ekranu, Snackbar sam znajdzie, gdzie się przyczepić.

Cofnięcie usunięcia – zadanie 7: `Snackbar.setAction("Cofnij", v -> { repository.add(...); adapter.addProduct(...); })`.

---

## 11. Gdzie tu jest MVC

| Warstwa | Klasa | Odpowiednik w Django |
|---|---|---|
| **Model** | `model/Product` (dane + `getGrossPrice`), `data/ProductRepository` (dostęp do danych) | `models.py` + ORM |
| **View** | `res/layout/*.xml`, `ProductAdapter` + `ViewHolder` (wypełnianie widoków) | szablony |
| **Controller** | `MainActivity`, `DetailActivity` (łączą zdarzenia z repozytorium) | `views.py` |

Adapter jest przy widoku, nie przy kontrolerze: **nie decyduje**, co zrobić po kliknięciu, tylko zgłasza przez interfejs. Activity nie wie, jak wygląda wiersz. Repozytorium nie wie, że istnieje ekran. Każda klasa ma jedną robotę.

Test z Django 03 („czy talerz gotuje?”): czy `getGrossPrice()` da się przetestować bez telefonu? Tak – to czysta Java, `new Product(...).getGrossPrice()` w zwykłym teście JUnit. Czy `ProductRepository.add()` da się przetestować? Tak. Czy `MainActivity`? Trudno – potrzebuje Androida. Dlatego logika jest w pierwszych dwóch, a nie w trzeciej. Testy w zadaniu 9.

---

## 12. Najczęstsze problemy

| Objaw | Przyczyna i rozwiązanie |
|---|---|
| lista pusta, bez błędu | brak `setAdapter` lub `setLayoutManager` (w XML lub w Javie), albo `getItemCount` zwraca 0, bo `setProducts` nie wywołane |
| `No adapter attached; skipping layout` | `setAdapter` wywołane za późno lub wcale |
| jeden wiersz na cały ekran | `layout_height="match_parent"` w `item_product.xml` – ma być `wrap_content` |
| wiersze bez treści | `bind()` nie wywołane w `onBindViewHolder`, albo `findViewById` szuka w złym layoucie |
| po przewinięciu wiersze mają cudze dane | w `bind()` ustawiasz coś warunkowo (`if available setAlpha(0.5)`) bez `else` – zrecyklingowany wiersz zachował stary stan. **Każdy atrybut ustawiaj w obu gałęziach** |
| klik daje zły produkt | pozycja zapamiętana w `onBindViewHolder` zamiast `getBindingAdapterPosition()` w listenerze |
| `IndexOutOfBoundsException` po usunięciu | `notifyItemRemoved` z nieaktualną pozycją, albo usunąłeś z repozytorium, nie z adaptera (lub odwrotnie) |
| `Inconsistency detected` | lista w adapterze zmieniona bez `notify…` |
| po obrocie nowy produkt znika | dodany tylko do adaptera, nie do repozytorium |
| `RecyclerView` na czerwono | brak zależności – `implementation("androidx.recyclerview:recyclerview:1.4.0")` |
| dialog wygląda staro | import `android.app.AlertDialog` zamiast `androidx.appcompat.app.AlertDialog` |
| kod „po dialogu” wykonuje się od razu | dialog nie blokuje – kod do lambdy przycisku |
| `ClassCastException` przy `getSerializableExtra` | w intencie jest inny typ, albo klasa nie `implements Serializable` |
| `NotSerializableException` | pole w `Product` typu, który nie jest `Serializable` (np. `Bitmap`, `Context`) |

---

## 13. Zadania

### Zadanie 1: Model

Klasa z Twojej domeny (`Listing`, `Booking`, `Post`…) w pakiecie `model`: minimum 5 pól, `final id`, gettery/settery, jedna metoda z logiką, `equals`/`hashCode` po `id`, `toString`, `Serializable`. Wygeneruj przez *Alt + Insert*, potem przeczytaj, co wygenerowało.

### Zadanie 2: Walidacja w setterze

`setPrice` rzuca `IllegalArgumentException` dla ceny ≤ 0. `setName` dla pustego. Sprawdź w `onCreate` przez `try/catch`, że działa. To jest hermetyzacja: obiekt sam pilnuje swojej poprawności.

### Zadanie 3: Repozytorium

Singleton z Twojej domeny: `getAll`, `getById`, `add`, `remove`, plus `update(obiekt)` i `search(String query)` (po nazwie, bez wielkości liter). 5 rekordów testowych w konstruktorze. Przetestuj w `onCreate` logami.

### Zadanie 4: Lista

`item_*.xml` z minimum trzema polami i ripple. Adapter z `ViewHolder` i interfejsem kliknięć. Lista w `MainActivity` z repozytorium. Dodaj logi w `onCreateViewHolder` i `onBindViewHolder`, zrób 100 rekordów, przewiń, policz – wynik do README.

### Zadanie 5: Dowód na recykling

W `bind()` ustaw kolor tła na czerwono **tylko** `if (!available)` – bez `else`. Przewiń. Opisz w README, co się dzieje i dlaczego. Napraw.

### Zadanie 6: Szczegóły przez id

Klik → `DetailActivity` dostaje `id`, pobiera z repozytorium. Obsłuż `null` przez `finish()`. Usuń rekord z repozytorium przed otwarciem (celowo, w kodzie) i sprawdź, że obrona działa.

### Zadanie 7: Usuń z cofnięciem

Długie przytrzymanie → `AlertDialog` → usunięcie z repozytorium i adaptera → `Snackbar` z akcją „Cofnij”, która przywraca (do repozytorium **i** adaptera, na tę samą pozycję – `notifyItemInserted(position)`).

### Zadanie 8: Dodaj na żywo

Launcher z M03 → `repository.add` → `adapter.addProduct` → Snackbar. Obróć po dodaniu – ma zostać. Potem celowo pomiń `repository.add` i obróć – opisz w README.

### Zadanie 9: Testy jednostkowe

W `app/src/test/java/...` (folder *test*, nie *androidTest*) klasa `ProductTest` z JUnit: `getGrossPrice` dla 100 → 123.0; `setPrice(-1)` rzuca wyjątek; `ProductRepositoryTest`: `add` zwiększa `getAll().size()`, `remove` nieistniejącego zwraca `false`. Prawy klik na test → *Run*. Zielone.

```java
import static org.junit.Assert.assertEquals;
import org.junit.Test;

public class ProductTest {
    @Test
    public void grossPrice_addsVat() {
        Product p = new Product(1, "X", 100, "A", true);
        assertEquals(123.0, p.getGrossPrice(), 0.001);
    }
}
```

### Zadanie 10: Siatka

Zmień `LinearLayoutManager` na `GridLayoutManager(this, 2)`. Dostosuj `item_*.xml` (pionowy układ, wyśrodkowanie). Zrzuty obu wersji do README.

### Zadanie 11: Repo

Commity: `feat: add Product model and repository`, `feat: add RecyclerView with adapter`, `feat: open detail by id`, `feat: delete with confirmation and undo`, `test: add Product and repository unit tests`. README: diagram klas (Product, Repository, Adapter, Activity – kto zna kogo).

---

## 14. Pytania kontrolne

Sprawdź, czy opanowałeś materiał. Odpowiedz sobie sam, bez zaglądania.

1. Po co klasa `Product`, skoro trzy `putExtra` działały?
2. Co to hermetyzacja i gdzie jest w `Product`? Co daje walidacja w setterze?
3. Dlaczego `equals`/`hashCode` po `id`? Gdzie w tym materiale są potrzebne?
4. Singleton – co to, jak się robi w Javie, dlaczego repozytorium nim jest? Jaki ma słaby punkt na Androidzie?
5. Dlaczego `getAll()` zwraca kopię listy?
6. Dlaczego `RecyclerView`, a nie `ListView`? Co znaczy „recykling”?
7. Trzy role: `RecyclerView`, `LayoutManager`, `Adapter`, `ViewHolder` – co robi każda?
8. `onCreateViewHolder` vs `onBindViewHolder` – kiedy wywoływane, ile razy przy przewijaniu 100 elementów?
9. Po co `ViewHolder`, skoro `findViewById` w `onBindViewHolder` by działało?
10. `inflate(R.layout.item_product, parent, false)` – co robi `false`?
11. Dlaczego pozycję bierzesz z `getBindingAdapterPosition()` w listenerze, a nie zapamiętujesz w `bind()`?
12. `notifyItemInserted` vs `notifyDataSetChanged` – różnica i kiedy które?
13. Dlaczego adapter zgłasza kliknięcie przez interfejs, zamiast sam otwierać `DetailActivity`?
14. W `bind()` ustawiłeś `setAlpha(0.5f)` tylko dla niedostępnych. Co się stanie po przewinięciu i dlaczego?
15. Ekran szczegółów dostaje `id`, nie obiekt. Trzy powody.
16. `Serializable` vs `Parcelable` – kiedy które? Dlaczego obiekt z intentu to kopia i co z tego wynika?
17. `AlertDialog.Builder` – jaki wzorzec? Dlaczego kod pod `show()` wykona się przed odpowiedzią użytkownika?
18. Dodajesz produkt: najpierw repozytorium czy adapter? Co się stanie przy odwrotnej kolejności po obrocie?
19. Które klasy z tego materiału da się przetestować bez telefonu, a których nie? Dlaczego logika jest w tych pierwszych?
20. Otwórz swój adapter: wskaż, gdzie jest tworzenie wiersza, gdzie wypełnianie, gdzie obsługa kliknięcia. Co się stanie, jeśli `getItemCount` zwróci liczbę większą niż rozmiar listy?
