
Typy proste to undefined, null, boolean, string, number.
Undefined to brak wartości. 
Null to pusta wartość. 


Typy złożone to obiekty.

typeof zwraca typ zmiennej


Jest tylko jeden typ dla liczb, który pozwala przechowywać liczby w różnych zapisach zarówno jako liczby całkowite, jak i zmiennoprzecinkowe. Wszystkie poniższe zapisy są poprawne i przechowują wartości typu numerycznego: const num = 5; const num = 5.0; const num = .2; const num = 2e5; const num = -0.15;

Typ złożony określany jest jako object i w potocznym rozumieniu obejmuje obiekty oraz tablice, choć jest to bardziej umowny podział, gdyż w praktyce, jak już wspominaliśmy, tablice w JavaScript są obiektami, a nie odrębnym typem.

Obiekt to pewien byt, przechowujący różne pola i funkcje. const person = { name: 'Jan', age: 30, address: {city: 'Warszawa', country: 'Polska'}, speak() { /* funkcja speak */ }, sleep() { /* funkcja sleep */ } };

Tablice są zbiorami pewnych danych, podobnie jak obiekty, jednakże dane te są przechowywane w określonej kolejności, a każdy element tablicy posiada swój unikalny index. Deklaruje się je przy użyciu nawiasów kwadratowych: const fruits = ['jabłko', 'wiśnia', 'gruszka']; Tablice mogą przechowywać wartości dowolnego typu, w tym również kolejne tablice (mówi się wtedy często o tzw. tablicach wielowymiarowych), oraz mogą przechowywać elementy o różnych typach, np.: const values = ['jabłko', 5, {age: 30}, [1, 2, 3]];

Zmienne vs stałe
Używa się let i const 
Przy let można zmienić wartość i typ

let value; //deklaracja zmiennej value = 5; //inicjalizacja zmiennej

Jeśli stała została zadeklarowana z wartością typu prostego, czyli string, number, undefined, null lub boolean, to nie będzie możliwości późniejszej ingerencji w tę wartość. Jeśli jednak stała przechowuje wartość typu złożonego, czyli obiekt, to jest tzw. stałą modyfikowalną. Przeanalizujmy przykład stałej przechowującej tablicę elementów typu string: const letters = ['a', 'b', 'c']; // próba zmiany typu wartości na number: letters = 5; // TypeError: Assignment to constant variable. letters; // ["a", "b", "c"] // próba modyfikacji elementów tablicy: letters[0] = 'nowy'; letters; // ["nowy", "b", "c"]

Podobne zachowanie występuje w przypadku przypisania do stałej jakiegoś obiektu — możliwe jest wtedy modyfikowanie wartości poszczególnych pól, dodawanie nowych, usuwanie istniejących itp. Nie można jednak do stałej przypisać całkowicie nowego obiektu lub wartości innego typu.

Konkatenacja stringów
Template stringi

const name = `${firstName} ${lastName}`; // ' Jan Kowalski'

Operatory porównania
=== sprawdza typy i wartości

'5' == 5;  // true, bo porównywane są tylko wartości, więc różnica typów (string vs number) nie ma znaczenia '5' === 5; // false, bo porównywane są wartości i typy, a te drugie są różne (string vs number)

Instrukcje warunkowe
Instrukcja warunkowa if posiada także wersję skróconą, określaną jako operator trójargumentowy (ternary operator). Forma ta jest często stosowana podczas deklarowania wartości dla zmiennych oraz w instrukcjach return funkcji. Jego składnia jest następująca: warunek ? polecenie jeśli true : polecenie jeśli false;

Pętle

const letters = ['a', 'b', 'c']; for (let index = 0; index < letters.length; index += 1) { console.log(letters[index]); };

For in jest używana do iteracji po polach w obiektach. For of po tablicy.

Konwersja typów zmiennych
Do false przekonwertują się: 
False
Undefined
Null
NaN
““ i ''
0

Każdy obiekt i tablica są traktowane jako true. Każda liczba jest konwertowana do true.

# Funkcje
Deklarację funkcji:

function name () { // polecenia wewnątrz funkcji name }

Innym sposobem stworzenia funkcji jest napisanie tzw. wyrażenia funkcyjnego w postaci: const name = function name () { // polecenia wewnątrz funkcji name };

Co ciekawe, gdy tworzymy funkcję jako wyrażenie funkcyjne, czyli — w pewnym uproszczeniu — funkcję przypisaną do zmiennej, to aby ją wywołać, musimy użyć nazwy tej zmiennej, a nie nazwy wskazanej po słowie function: const fn = function sum (a, b) { return a + b; }; sum(5, 5); // Uncaught ReferenceError: sum is not defined fn(5, 5);  //10

Stosując wyrażenia funkcyjne najczęściej używa się tzw. funkcji anonimowych, czyli zapisu z pominięciem nazwy:

const fn = function (a, b) { return a + b; }; lub zapisu określanego jako arrow function (tzw. funkcje strzałkowe), które zapisuje się jako: const sum = (a, b) => { return a + b; };

Co to jest hosting? Inaczej będzie z var inaczej z const
# zakres zmiennych
Otóż obecnie w języku JavaScript mamy trzy podstawowe rodzaje zakresu — globalny, funkcyjny oraz blokowy. 

Zakres globalny Zacznijmy od zakresu globalnego. Jest to zakres najwyższego poziomu, w którym znajduje się często wiele obiektów dostarczanych nie tyle przez sam język, co bardziej przez środowisko, jak obiekt window, document itp.

Zasięg funkcyjny
const user = { name: 'Tomek', age: 40 };
function getName() { const prefix = 'Imię użytkownika: '; return prefix + user.name; } getName(); // "Imię użytkownika: Tomek" prefix;    // Uncaught ReferenceError: prefix is not defined Obiekt user zadeklarowaliśmy w zasięgu globalnym, więc będzie dostępny w każdy miejscu kodu, a tym samym również wewnątrz funkcji getName. Z kolei stała prefix znajduje się w tzw. ciele funkcji getName (body) co sprawia, że jest ona stałą o zasięgu funkcyjnym.

W JavaScript mamy do dyspozycji jeszcze jeden rodzaj zakresu, tzw. zakres blokowy. Generalnie blokiem kodu nazywamy fragment zamknięty w nawiasy klamrowe. Najprostszym blokiem kodu będzie zapis: { const price = 100; } price;  // Uncaught ReferenceError: price is not defined



## funkcje które od razu się wykonują 
Nazywają się IIFE

(function () { // instrukcje do wykonania })();

Te dwa nawiasy są ważne, świadczą o tym że ta funkcja zostanie od razu wykonana
















