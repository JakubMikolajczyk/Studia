# Sprawozdanie - Część B: Rasterio

## Wstęp
Celem zadania było przeanalizowanie zdjęcia satelitarnego Sentinel-2 L2A z 6 października 2026 r. dla Opola i okolic (pasma `B04` - Red i `B08` - NIR) z wykorzystaniem bibliotek Rasterio i GeoPandas. W ramach ćwiczenia obliczono wskaźnik roślinności NDVI, sklasyfikowano pokrycie terenu oraz sprawdzono, które dzielnice Opola są najbardziej zielone.

## 2. Otwarcie pliku i metadane
- Otwarto pliki `dane/S2_L2A_2026-10-06_B04.tiff` i `dane/S2_L2A_2026-10-06_B08.tiff` przez `with rasterio.open(...)` i porównano ich metadane.
- Oba rastry mają identyczne parametry: format `GTiff`, 1 pasmo typu `float32`, wymiary `2083 × 1717` pikseli, układ `EPSG:4326`, rozdzielczość ok. `9e-05°`, kompresję `deflate` oraz brak ustawionej wartości `nodata` (`None`).
- Samo otwarcie pliku odczytuje tylko nagłówek i metadane bez ładowania pikseli do pamięci.

## 3. Piksel ↔ współrzędne
- Sprawdzono transformację afiniczną `src.transform` i przeliczono indeks środkowego piksela `(858, 1041)` na współrzędne geograficzne `(17,989082, 50,668332)` za pomocą `src.xy()`, a potem z powrotem przez `src.index()`.
- Odczytano wartości tylko tego jednego piksela przy użyciu `window=` (bez wczytywania całego rastra): `Red = 0,062`, `NIR = 0,2895`, co daje `NDVI = 0,647`.
- Wyświetlono pasmo `B04` z zaznaczonym pikselem na mapie Folium. W układzie `EPSG:4326` piksel `9e-05° × 9e-05°` w okolicy Opola nie jest kwadratem w terenie (ma ok. `6,3 × 9,9 m`).

## 4. Odczyt pasm i statystyki
- Wczytano oba pasma z `masked=True` i policzono podstawowe statystyki:
  - `Red (B04)`: zakres `0 - 1,5514`, średnia `0,0571`, mediana `0,0478`, odch. std. `0,0458`,
  - `NIR (B08)`: zakres `0 - 1,5103`, średnia `0,2013`, mediana `0,2024`, odch. std. `0,0918`.
- Ponieważ w plikach `nodata = None`, liczba zamaskowanych pikseli wyniosła `0`, a czarne krawędzie poza sceną widoczne na mapach i histogramie mają wartość `0` w obu pasmach.
- Na mapach w skali szarości widać, że woda jest ciemna w obu pasmach, a roślinność jest ciemna w `Red` i jasna w `NIR`.

## 5. Wspólna siatka w metrach
- Potwierdzono, że oba pasma mają tę samą siatkę (`CRS`, rozdzielczość, wymiary i `transform`), ale w stopniach (`EPSG:4326`), co nie nadaje się do liczenia powierzchni.
- Przeprojektowano oba pasma za pomocą `calculate_default_transform` i `reproject` (`Resampling.bilinear`) do polskiego układu metrycznego `EPSG:2180` z natywną rozdzielczością `10 × 10 m`.
- Rozmiar rastra zmienił się z `1717 × 2083` pikseli w `EPSG:4326` na `1736 × 1348` pikseli w `EPSG:2180`.

## 6. Obliczenie NDVI
- Policzono wskaźnik `NDVI = (NIR - Red) / (NIR + Red)` i zamaskowano niepoprawne piksele (`0 / 0` na czarnych krawędziach zamieniło się w `NaN`).
- Średnie NDVI dla całej sceny wyniosło `0,553` (zakres od `-0,64` do `0,93`):
  - maksimum (roślinność) - piksel `(174, 1117)`: `NDVI = 0,931`,
  - mediana - piksel `(701, 275)`: `NDVI = 0,626`,
  - minimum (woda) - piksel `(57, 353)`: `NDVI = -0,636`.
- Na mapie i histogramie wyraźnie oddzielają się piksele wody (`< 0`), zabudowy/gołej gleby (`0 - 0,2`) oraz roślinności (`> 0,5`).

## 7. Klasyfikacja i powierzchnie
- Sklasyfikowano NDVI przez `np.digitize` z progami `[0,0, 0,2, 0,5]` i policzono powierzchnię każdej klasy (1 piksel w `EPSG:2180` to `100 m²`):
  - `woda`: 17 876 px - 178,8 ha (0,8%),
  - `zabudowa / goła gleba`: 247 865 px - 2478,6 ha (11,7%),
  - `rzadka roślinność`: 544 724 px - 5447,2 ha (25,7%),
  - `gęsta roślinność`: 1 305 382 px - 13053,8 ha (61,7%).
- Wygenerowano mapę klas pokrycia terenu (`Klasy NDVI`), na której widać Odrę, zbiorniki wodne, zabudowę miasta oraz kompleksy leśne.

## 8. Statystyki strefowe (z GeoPandas)
- Wczytano granice 29 dzielnic Opola (`dane/opole_districts.geojson`), przeliczono je do `EPSG:2180` i wycięto dla każdej z nich piksele NDVI przez `rasterio.mask.mask`.
- Odrzucono 12 dzielnic, które miały mniej niż 50% pokrycia sceną (zaznaczone linią przerywaną na mapie), bo wynik z małego skrawka nie byłby miarodajny.
- Wśród pozostałych 17 dzielnic:
  - najbardziej zielone: `Grudzice` (`0,717`), `Nadodrze` (`0,661`), `Malina` (`0,539`), `Grotowice` (`0,509`, pokrycie 85%),
  - najmniej zielone: `Stare Miasto` (`0,362`), `Śródmieście` (`0,370`), `Chabry` (`0,391`).

## 9. Zapis wyniku do GeoTIFF
- Zaktualizowano profil wejściowego pliku (`crs="EPSG:2180"`, `width=1348`, `height=1736`, `dtype="float32"`, `nodata=np.nan`, `compress="deflate"`) i zapisano wynikowy raster do `wyniki/ndvi.tif` z opisem pasma `"NDVI"`.
- Użyto typu `float32`, ponieważ NDVI przyjmuje wartości ułamkowe z przedziału `[-1, 1]`, oraz `nodata=nan`, bo każda liczba z tego zakresu jest poprawną wartością wskaźnika.

## Podsumowanie
Scena obejmuje w większości tereny zielone (łącznie ponad 87% powierzchni stanowi roślinność, z czego 61,7% to gęsta roślinność). Połączenie Rasterio i GeoPandas pozwoliło wyznaczyć poziom zieleni w poszczególnych dzielnicach Opola - najwyższe wartości NDVI występują w dzielnicach z dużym udziałem lasów i terenów otwartych (`Grudzice`, `Nadodrze`), a najniższe w gęsto zabudowanym centrum (`Stare Miasto`, `Śródmieście`).
