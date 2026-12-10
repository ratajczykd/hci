# Komunikacja Człowiek-Komputer :walking: :left_right_arrow: :computer:

*Human-Computer Interaction*


Przedmiot prowadzony jest dla studentów 2-ego roku kierunku kognitywistyka na Uniwersytecie Adama Mickiewicza w Poznaniu. :mortar_board:

### :e-mail: Kontakt do prowadzących

 * zaj. 1-5: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; mgr Agnieszka Smolnicka, `agnieszka.smolnicka[at]amu.edu.pl`, dyżur: wt. 15:15-16:15, pok. 110
 * zaj. 6-8: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; dr Aleksandra Wasielewska, `aleksandra.wasielewska[at]amu.edu.pl`, dyżur: czw. 12:00-14:00, pok. LBR
 * zaj. 9-15: &nbsp;&nbsp;&nbsp; dr Dawid Ratajczyk, `dawid.ratajczyk[at]amu.edu.pl`,  dyżur: czw. 12:00-14:00, pok. LBR
 * wykład: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; dr inż. Marcin Jukiewicz (koordynator), `marcin.jukiewicz[at]amu.edu.pl`


### :books: Z czego składa się kurs?

Kurs składa się z czterech części:
 1. Elementy Computer Science
 2. Tworzenie stron internetowych
 3. Elementy Human-Robot Interaction
 4. Analiza biosygnałów


Oceny wystawiane są na podstawie **zadań** wykonywanych w trakcie zajęć lub w domu, **wejściówek** oraz na podstawie **projektu** dotyczącego interfejsów mózg komputer.



 **Uwaga** :office: Zgodnie z regulaminem studiów obowiązują dwie nieobecności, niezależnie od tego, czy są one usprawiedliwione, czy nie. :blue_book:


## Terminarz zajęć
| lp. | Temat | Data (piątek/wtorek) | Zadanie | Liczba punktów |						
| --- |	------- | ----- | ------- | ----------- |					
|1.|	Liczby binarne | 2/6.10.26	|	Praca domowa	|	2	|
|2.|	Bramki logiczne	| 9/13.10.26 |	-	|	-	|
|3.|	HTML	| 16/20.10.26 |	-	|	-	| 
|4.|	CSS	| 23/27.10.26 |	-	|	- |  
|5.| Markdown | 30.10/3.11.26 | Praca na zajęciach | 2 |
|6.|	Elementy Human-Robot Interaction	1 | 6/10.11.26 |	Praca na zajęciach/domowa	|	3	|
|7.|	Elementy Human-Robot Interaction 2	| 13/17.11.26 |	-	|	-	|
|8.| Elementy Human-Robot Interaction 3 | 20/24.11.26 | - | - |
|9.|	Analiza sygnałów 1 | 4/8.12.26	|	- |	-	|
|10.|	Analiza sygnałów 2	| 11/15.12.26 |	Praca domowa	|	2 |
|11.| Wykrywanie mrugnięć | 18/22.12.26 | - | - |
|12.|	Zbieranie danych do projektu	| 8/12.01.27 |	-	|	-	|
|13.| Konsultacje projektowe	| 13-14.01.27 | -	|	-	|
|14.|	ERP	| 15/19.01.27 |	-	| -	|
|15.|	Poprawka	| 26.01.27 |	-	|	-	|
|   |   |   | Wejściówki | 9 |
|   |	  |  	| Projekt | 12 |
|  	|	  |  	| **Suma** | **30** |


### Zadania domowe proszę wysyłać na adres mailowy prowadzącego dane zajęcia. Czas na wykonanie to tydzień. 


<hr/>

# 🧠 Projekt HCI: Analiza danych EMG (mrugnięcia, offline)

*Speller offline*

### Cel
Odtworzenie słowa wymruganego przez użytkownika na podstawie dwóch plików:
- `litery_czas.txt` – zapis momentów wyświetlania liter  
- `mrugniecia.txt` – zapis momentów wykrycia mrugnięć  

Należy dopasować momenty mrugnięć do liter i sprawdzić, jakie słowo zostało „wymrugane”.  
Projekt koncentruje się na **analizie danych i dekodowaniu offline**.

### Co przygotować przed zbieraniem danych
Do zajęć **8 i 12 stycznia 2027 r.** należy przygotować **program do wyświetlania liter**, który:
- wyświetla kolejne litery alfabetu w pętli (np. co 1 sekundę; z uwzględnionymi przerwami na swobodne mruganie) 
- zapisuje literę i czas jej wyświetlenia do pliku `litery_czas.txt`:
```python
with open("litery_czas.txt", "a") as f:
    f.write(f"{litera},{time.time():.6f}\n")
```
### 🧾 Punktacja (maks. 12 pkt)

| Element | Punkty |
|----------|---------|
| Zebranie danych | 1 | 
| Wczytanie i wizualizacja danych | 3 |
| Analiza główna (dekodowanie) | 4 | 
| Analiza błędów | 1 | 
| Refleksja i raport | 3 | 

---

## 📅 Terminy

- **8 i 12 stycznia 2027 r.** – przygotowanie programu (liter lub bodźców) na zajęcia z rejestracją danych
- **13 i 14 stycznia 2027 r** - nieobowiązkowe konsultacje projektowe między godziną 14:00 i 16:00 (umawianie mailowe)
- **20 stycznia 2027 r.** – termin oddania projektu

---

## 📦 Pliki do przesłania

Wysyłacie w jednej spakowanej paczce (`.zip`):

1. `projekt.ipynb` (Jupyter Notebook) **i** `projekt.pdf` (raport)  
2. Dane:  
   - `litery_czas.txt`  
   - `mrugniecia.txt`  
3. Program użyty do prezentacji:  
   - `wyswietlacz_liter.py` 

---

## 💡 Wskazówki

- Do dopasowania czasów mrugnięć i bodźców można użyć funkcji łączenia danych według najbliższego czasu (np. pd.merge_asof()).  
- Do wizualizacji wyników przydadzą się biblioteki: `matplotlib` lub `seaborn`.  
- Raport powinien krótko opisywać przebieg pracy, zastosowane metody, uzyskane wyniki oraz wnioski (plik pdf).
<hr>

# Kryteria oceny z przedmiotu

| Ocena | L. punktów |
|------------------------|:---------:|
| bardzo dobry (5,0)     | ⩾ 27    |
| dobry plus (4,5)       | 24 - 26,5 |
| dobry (4,0)            |  21 - 23,5  |
| dostateczny plus (3,5) | 19,5 - 20,5 |
| dostateczny (3,0)      | 18 - 19 |
| niedostateczny (2,0)   | < 18   |


### Poradnik uzyskania maksymalnej liczby punktów z zadań 
* Przeczytaj polecenie i wykonaj dokładnie to o co jesteś proszony/a
* Ustrukturyzuj kod i odpowiedzi w zadaniach, aby jasne było co miałeś/aś na myśli
* Pamiętaj o opisywaniu osi wykresów - jaka zmienna jest prezentowana oraz w jakich jednostkach
* Podpisz się na arkuszu 

### Instalacja Jupyter notebook:
W wierszu poleceń:
```
 pip install notebook
```
Aby uruchomić notebook wpisujemy w wierszu poleceń:
```
jupyter notebook
```
lub (bardziej skuteczne, jeśli nie mamy polecenia "jupyter")
```
python -m notebook
```

Środowisko Dziobak: [http://150.254.90.119:13120](http://150.254.90.119:13120) \
Logowanie za pomocą loginu z USOSa i hasła ustalonego przy pierwszym logowaniu (do Dziobaka).


