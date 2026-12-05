# Sprawozdanie - Simple Cars Detector

## Wstęp
Celem ćwiczenia było napisanie aplikacji webowej w Streamlit, która wczytuje ortofotomapę w formacie GeoTIFF (`data/centrum_10cm.tif`, fragment Opola w układzie `EPSG:2180`, rozdzielczość 10 cm/piksel), wykrywa na niej pojazdy modelem YOLO, rysuje ramki na interaktywnym podglądzie i wyświetla tabelę ze współrzędnymi na mapie.

## Przygotowanie środowiska
- Utworzono katalog projektu z podkatalogiem `data/` na ortofotomapę `centrum_10cm.tif`.
- Założono środowisko wirtualne (`python3 -m venv venv`, Python 3.14) i zainstalowano potrzebne paczki: `streamlit>=1.50`, `ultralytics`, `rasterio`, `plotly`, `pandas` i `pillow`.

## B1. Strona w Streamlit
- Utworzono podstawową wersję `app.py` z konfiguracją strony (`st.set_page_config(..., layout="wide")`), tytułem (`st.title`) i krótkim opisem (`st.write`).
- Sprawdzono uruchomienie aplikacji przez `streamlit run app.py` (lokalnie pod `http://localhost:8501`).
- W Streamlit każda interakcja na stronie (kliknięcie, przesunięcie suwaka, wgranie pliku) uruchamia cały skrypt od początku do końca, dlatego w kolejnych etapach użyto `st.session_state` do trzymania wyników oraz `@st.cache_data` i `@st.cache_resource` do buforowania pliku i modelu.

## B2. Wczytywanie obrazów
- Zamiast zwykłego odczytu przez PIL wczytano pliki GeoTIFF z pamięci (`st.file_uploader` + `rasterio.io.MemoryFile`) w funkcji `read_geotiff` z dekoratorem `@st.cache_data`. Funkcja pobiera maks. 3 pierwsze pasma, przestawia wymiary na `(H, W, 3)` i rozciąga wartości do `uint8` (percentyle 2-98% w `to_uint8`), żeby działała też dla obrazów 16-bitowych lub zmiennoprzecinkowych.
- Dla `data/centrum_10cm.tif` panel boczny (`st.sidebar`) pokazał:
  - rozmiar: `8000 x 8000 px`, 3 pasma (`uint8`),
  - układ współrzędnych: `EPSG:2180`,
  - rozmiar piksela: `0,10 x 0,10 m`.
- W ramach zadania dopisano w panelu bocznym współrzędne narożników obrazu przeliczone przez `meta["transform"]`:
  - lewy górny `(0, 0)`: `(423584,00; 312174,00)`,
  - prawy dolny `(8000, 8000)`: `(424384,00; 311374,00)`.
- Zwykłe `st.image` zastąpiono interaktywnym wykresem Plotly (`image_source`, `interactive_view`). Do podglądu obraz jest zmniejszany do maks. 3000 px i pakowany do JPEG (skala 2,67 px oryginału na 1 px podglądu), ale osie wykresu zostały w pikselach oryginału, z włączonym przesuwaniem (`dragmode="pan"`) i zoomem kółkiem (`scrollZoom`).

**Pytanie:** Obraz ma 8000 px boku przy pikselu 10 cm. Jaki obszar w terenie obejmuje? Ile pikseli długości ma typowy samochód osobowy (ok. 4,5 m)?  
**Odpowiedź:** Bok obrazu ma `8000 * 0,1 m = 800 m`, więc cały obszar to `800 x 800 m`, czyli `640 000 m²` (64 ha / 0,64 km²). Samochód o długości 4,5 m ma ok. `4,5 / 0,1 = 45` pikseli.

## B3. Dodanie modelu
- Pobrano model `yolo11n-obb.pt` (wersja nano zwracająca obrócone prostokąty OBB, trenowana na zbiorze lotniczym DOTA) i sprawdzono listę jego 15 klas, z których interesują nas `small vehicle` i `large vehicle`.
- Ładowanie modelu zamknięto w funkcji `load_model()` z `@st.cache_resource`, żeby model był wczytywany raz, a nie przy każdym odświeżeniu skryptu.
- Dodano przycisk `Wykrywaj` uruchamiający predykcję na całym obrazie naraz (`conf=0.25`, po odwróceniu kanałów z RGB na BGR) wraz z podsumowaniem klas i podglądem z `result.plot()`.
- Na całym obrazie `8000 x 8000 px` model wykrył tylko 48 obiektów (`small vehicle`: 46, `large vehicle`: 1, `bridge`: 1), mimo że na parkingach widać setki samochodów. Wynika to ze skalowania wejścia sieci (ok. 8-krotne zmniejszenie zamienia samochód o długości ~45 px w plamkę 5-6 px). Poza tym wynik znikał po każdej kolejnej interakcji, bo był trzymany tylko w zmiennej lokalnej.

## B4. Wykrywanie i zaznaczanie obiektów
- Zastąpiono detekcję na całym obrazie podziałem na nakładające się kafelki `1024 x 1024 px` z zakładką `128 px` (`tiles`, `detect_tile`). Każdy kafelek trafia do modelu w natywnej rozdzielczości (`imgsz=1024`) z niskim progiem `MIN_CONF = 0.1` i `agnostic_nms=True` (żeby ten sam samochód nie wpadał jednocześnie jako `small` i `large vehicle`).
- Z wyników zostawiono tylko klasy pojazdów i odfiltrowano duplikaty z pasa zakładki (zostaje wykrycie z tego kafelka, w którego wewnętrznej części z marginesem 64 px leży środek ramki), a współrzędne narożników przeliczono na cały obraz.
- Podczas przetwarzania kafelków pokazywany jest pasek postępu (`st.progress`), a lista ramek zapisywana jest w `st.session_state` (czyszczonym po wgraniu innego pliku). Dzięki temu suwak progu pewności (0,10-0,95, domyślnie 0,25) filtruje już gotową listę bez ponownego odpalania YOLO.
- W `interactive_view` wszystkie ramki rysowane są w jednej serii `go.Scatter` (rozdzielone `None`), a w środkach ramek dodano niewidoczne punkty z opisem klasy i pewności po najechaniu kursorem.
- Dodano funkcję `results_table`, która liczy środki ramek w `float64` (żeby nie zgubić precyzji przy 6-cyfrowych współrzędnych PL-1992) i przelicza je przez `meta["transform"]` na współrzędne w `EPSG:2180`.
- Liczba wykrytych pojazdów dla `data/centrum_10cm.tif` (81 kafelków) w zależności od progu pewności:
  - `conf >= 0,10`: 1563 (`small vehicle`: 1530, `large vehicle`: 33),
  - `conf >= 0,25`: 1422 (`small vehicle`: 1391, `large vehicle`: 31),
  - `conf >= 0,50`: 1223 (`small vehicle`: 1195, `large vehicle`: 28),
  - `conf >= 0,75`: 772 (`small vehicle`: 764, `large vehicle`: 8).
- Przykładowy wpis z tabeli wyników (`conf >= 0,25`): `small vehicle`, pewność `0,82`, piksel `(177, 605)`, współrzędne `EPSG:2180`: `(423601,67; 312113,49)`.

**Pytanie:** Ile kafelków powstanie dla obrazu 8000 x 8000 px?  
**Odpowiedź:** Przy kafelku 1024 px i zakładce 128 px krok wynosi 896 px, co daje po 9 kafelków w pionie i poziomie, czyli łącznie `9 * 9 = 81` kafelków.

## Podsumowanie
Udało się zbudować działającą aplikację w Streamlit, która wczytuje GeoTIFF, wykrywa pojazdy modelem `YOLO11n-obb`, zaznacza je na interaktywnym podglądzie i podaje ich współrzędne w układzie `EPSG:2180`. Największą różnicę zrobiło podzielenie obrazu `8000 x 8000 px` na 81 kafelków z zakładką: przy progu `0,25` liczba znalezionych pojazdów wzrosła z 47 (cały obraz naraz) do 1422. Dzięki cache i `st.session_state` można przesuwać suwak progu pewności i przeglądać wyniki bez czekania na ponowne uruchomienie modelu.
