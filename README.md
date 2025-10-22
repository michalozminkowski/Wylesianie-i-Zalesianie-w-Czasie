# Wylesianie i Zalesianie w Czasie

Interaktywna wizualizacja 3D w OpenGL prezentująca zmiany pokrycia lasów w Polsce na przestrzeni lat, bazująca na danych Głównego Urzędu Statystycznego (GUS).

## Podgląd Projektu

Projekt oferuje interaktywną wizualizację 3D środowiska leśnego oraz widok statystyczny prezentujący dane historyczne.

### Scena 3D (Lato)
![Las latem](summer.gif)

### Scena 3D (Zima)
![Las zimą](winter.gif)

### Mapa Statystyczna
![Mapa statystyczna](stats.gif)

---

## O Projekcie

Głównym celem projektu jest graficzne i interaktywne przedstawienie **rzeczywistych danych Głównego Urzędu Statystycznego (GUS)** dotyczących procesów wylesiania i zalesiania na terenach Polski. Aplikacja, stworzona w środowisku OpenGL, pozwala użytkownikowi nie tylko na obserwację zmian statystycznych, ale także na wizualne doświadczenie symulowanego środowiska leśnego w różnych porach roku.

---

## Kluczowe Funkcjonalności i Elementy Grafiki

Projekt łączy analizę danych z renderowaniem grafiki 3D w czasie rzeczywistym.

### 1. Interaktywna Analiza Danych

* **Panel Sterowania:** Projekt wykorzystuje interaktywny panel (suwak), który pozwala użytkownikowi na płynne "skakanie" pomiędzy różnymi latami.
* **Dynamiczne Statystyki:** W widoku "z daleka" (mapa regionu), prezentowane są słupki statystyczne. Ich **wysokość oraz kolor zmieniają się dynamicznie** w zależności od wybranych dat, odzwierciedlając zmiany w poziomie zalesienia lub wylesienia.
* **Źródło Danych:** Wszystkie prezentowane dane statystyczne pochodzą z oficjalnych zasobów **Głównego Urzędu Statystycznego (GUS)**.

### 2. Generowanie Świata i Środowisko 3D

* **Proceduralne Generowanie Terenu:** Powierzchnia ziemi, w tym nierówności terenu oraz góra, została wygenerowana przy użyciu skryptu w języku **Python**. Skrypt ten stworzył plik z siatką (mesh) terenu użytą w scenie.
* **Pory Roku:** Użytkownik może obserwować wygenerowany las w dwóch wariantach sezonowych: letnim i zimowym.
* **Losowe Rozmieszczenie Obiektów:** Aby uzyskać naturalny i unikalny wygląd świata przy każdym uruchomieniu, obiekty takie jak drzewa i krzewy są **generowane losowo** na mapie.

### 3. Szczegóły Graficzne i Techniczne (OpenGL)

* **Modele Drzew:** W scenie wykorzystano trzy różne typy modeli drzew.
* **Struktura Modeli:** Drzewa składają się z **dwóch oddzielnych siatek (mesh)**: jednej dla pnia i drugiej dla liści. Pozwala to na łatwą podmianę tekstur liści (np. na wersję zimową/bez liści).
* **Technika Billboardów:** Do renderowania krzaków wykorzystano billboardy. Są to obiekty 2D (tekstury), które zawsze są zwrócone przodem do kamery, co jest wydajnym obliczeniowo sposobem na symulowanie gęstej, niskiej roślinności.

### 4. Sterowanie

* **Pełna Kontrola Kamery:** Użytkownik ma pełną swobodę poruszania się w świecie 3D (ruch przód/tył, lewo/prawo, góra/dół) oraz obrotu (rozglądanie się) we wszystkich kierunkach.
* **Kontrola Jasności:** Aplikacja pozwala również na sterowanie ogólną jasnością sceny.
