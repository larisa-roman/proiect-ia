# Optimizare 2D folosind Evoluția Diferențială (Differential Evolution)

Proiect realizat în cadrul disciplinei **Inteligență Artificială**, care implementează algoritmul de **Evoluție Diferențială (DE) standard** pentru rezolvarea a două probleme practice de optimizare continuă în plan 2D: poziționarea routerelor Wi-Fi într-o clădire cu pereți și amplasarea depozitelor cu restricții de capacitate.
       
---

## Descrierea proiectului

Aplicația demonstrează aplicabilitatea metaheuristicii **Evoluție Diferențială** în probleme spațiale cu spații de căutare continue și restricții geometrice sau de resurse. În ambele scenarii, algoritmul caută coordonatele optime `(x, y)` ale elementelor plasate în plan, evaluând calitatea fiecărei soluții printr-o funcție obiectiv (fitness) dedicată.

---

## Problemele abordate

### 1. Poziționarea routerelor Wi-Fi într-o clădire cu pereți
* **Obiectiv:** Găsirea coordonatelor 2D optime pentru un număr dat de routere Wi-Fi, astfel încât acoperirea și intensitatea semnalului la nivelul întregii clădiri să fie maxime.
* **Modelare:** Planul clădirii este reprezentat 2D și include pereți/obstacole care atenuează semnalul. Puterea semnalului în fiecare punct din clădire scade odată cu distanța față de router și suferă pierderi suplimentare la traversarea fiecărui perete.
* **Restricții:** Routerele trebuie amplasate în interiorul limitelor clădirii (fără a se suprapune cu pereții).

### 2. Amplasarea depozitelor cu restricții de capacitate
* **Obiectiv:** Determinarea pozițiilor 2D optime pentru un set de depozite, astfel încât costul total de transport către punctele de cerere (clienți/magazine) să fie minim.
* **Modelare:** Fiecare client are o poziție și o cerere specifică, iar costul de transport depinde de distanța până la depozitul care îl deservește.
* **Restricții:** Fiecare depozit are o capacitate maximă de stocare/livrare care nu poate fi depășită. Soluțiile care încalcă limitele de capacitate sunt penalizate în funcția obiectiv (sau ajustate prin mecanisme de alocare).

---

## Algoritmul utilizat: Evoluția Diferențială (DE) standard

Algoritmul operează asupra unei populații de vectori candidati (unde fiecare vector codifică coordonatele 2D ale routerelor sau depozitelor) și evoluează iterativ prin patru etape principale:

1. **Inițializare:** Generarea aleatorie a populației inițiale în interiorul domeniului 2D valid.
2. **Mutație:** Crearea unui vector mutant pentru fiecare individ folosind diferența ponderată dintre alți indivizi din populație (schema standard `DE/rand/1`).
3. **Încrucișare (Crossover):** Combinarea vectorului țintă cu vectorul mutant pentru a obține un vector de probă (*trial vector*), controlată de probabilitatea de încrucișare.
4. **Selecție:** Compararea vectorului de probă cu vectorul curent și păstrarea în generația următoare a soluției cu o valoare mai bună a funcției obiectiv.

**Parametri principali configurabili:**
* `NP` – dimensiunea populației
* `F` – factorul de scalare (mutație)
* `CR` – rata de încrucișare (crossover)
* `G_max` – numărul maxim de generații (criteriul de oprire)

---

## Funcționalități planificate / implementate

* Selectarea problemei de optimizare (Routere Wi-Fi / Depozite)
* Configurarea parametrilor algoritmului DE și ai scenariului (număr de routere/depozite, capacități, planul pereților)
* Vizualizarea 2D a soluției obținute (harta semnalului Wi-Fi / alocarea clienților la depozite)
* Afișarea evoluției funcției obiectiv pe parcursul generațiilor (grafic de convergență)
