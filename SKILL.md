---
name: stochastic-multi-agent-consensus
description: >
  Uruchom N agentów z tym samym promptem (z lekkimi wariacjami framingu), aby
  niezależnie przeanalizowali problem, a następnie zagreguj wyniki przez konsensus.
  Używaj do podejmowania decyzji, rankingowania opcji, analizy strategicznej lub
  każdego problemu, w którym chcesz odfiltrować halucynacje i wydobyć pomysły o dużej
  wariancji. Wyzwalacze: "konsensus" / "consensus", "zapytaj agentów" / "poll agents",
  "konsensus stochastyczny" / "stochastic consensus", "uruchom N agentów do analizy" /
  "spawn N agents to analyze", "głosowanie wieloagentowe" / "multi-agent vote",
  "policz głosy", "co myśli 10 agentów" / "what do 10 agents think", "weź kilka opinii" /
  "get multiple opinions", "zrób ankietę na temat [X]" / "poll on [topic]" oraz
  /stochastic-multi-agent-consensus.
allowed-tools: Read, Grep, Glob, Bash, Task, Write, Edit
---

# Stochastyczny konsensus wieloagentowy

Uruchom N agentów (domyślnie 10) z identycznym kontekstem i niemal identycznymi
promptami. Każdy niezależnie analizuje problem i produkuje ustrukturyzowaną odpowiedź.
Zagreguj wyniki, znajdując konsensus (mode), rozbieżności (splity) oraz outliery
(unikalne pomysły).

## Dlaczego to działa

Ta metoda wykorzystuje stochastyczną zmienność w odpowiedziach LLM. To jak odpytanie
10 ekspertów zamiast jednego.

- **Mode (najczęstsza odpowiedź)** odfiltrowuje halucynacje i indywidualne uprzedzenia
  pojedynczego uruchomienia. Jeśli 8 z 10 agentów mówi to samo, to sygnał, nie szum.
- **Rozbieżności (splity)** ujawniają prawdziwe kwestie sporne, w których wymagany jest
  osąd — to miejsca, gdzie problem jest naprawdę trudny, a nie gdzie model "zgaduje".
- **Outliery (unikalne pomysły)** wydobywają kreatywne rozwiązania, które pojedyncze
  uruchomienie by przeoczyło. Jeden agent na 10 może zaproponować coś genialnego.

Cel: jednocześnie wyłapać rozwiązania POWTARZALNE (konsensus) i NIETYPOWE (outliery).

## Wykonanie

### 1. Sparsuj prośbę

Wyciągnij z wiadomości użytkownika:
- **Problem / pytanie** do przeanalizowania.
- **Liczbę agentów N** — domyślnie 10. Użytkownik może nadpisać ("uruchom 5 agentów",
  "zapytaj 20 agentów").
- **Format wyjścia** — co każdy agent ma wyprodukować (ranking, rekomendacja, tak/nie,
  ocena 1-10, lista pomysłów...). Jeśli nieokreślony, dobierz format pasujący do typu
  problemu i poinformuj o nim użytkownika.

Jeśli problem jest niejasny lub zbyt szeroki, zadaj JEDNO pytanie doprecyzowujące,
zanim ruszysz dalej — inaczej zmarnujesz N×koszt na złym pytaniu.

### 2. Przygotuj wspólny kontekst + prompt dla agentów

Zbuduj JEDEN wspólny blok kontekstu (te same fakty, dane, ograniczenia dla wszystkich
agentów) oraz prompt z **lekkimi wariacjami framingu**, by wykorzystać stochastyczność.
Wariacje nie mogą zmieniać samego pytania — zmieniają tylko perspektywę / rolę.

Przykładowe wariacje framingu (rotuj je między agentami):
- "Jesteś sceptycznym analitykiem ryzyka."
- "Jesteś optymistycznym strategiem nastawionym na wzrost."
- "Jesteś inżynierem patrzącym na wykonalność."
- "Jesteś użytkownikiem końcowym oceniającym praktyczność."
- "Jesteś doświadczonym konsultantem — patrz na to chłodno i liczbowo."
- (dla pozostałych agentów: neutralny framing bez roli, dla "czystej" próbki)

**Szablon promptu dla pojedynczego agenta:**

```
[WARIACJA FRAMINGU — np. "Jesteś sceptycznym analitykiem ryzyka."]

KONTEKST (identyczny dla wszystkich):
<wklej wspólny kontekst: problem, dane, ograniczenia>

ZADANIE:
Przeanalizuj problem niezależnie. Nie próbuj zgadnąć "poprawnej" odpowiedzi
— podaj SWOJĄ analizę.

ODPOWIEDZ ŚCIŚLE W TYM FORMACIE (i tylko w nim):
- REKOMENDACJA: <jedno zdanie / jedna opcja / tak-nie / ocena — zależnie od formatu>
- PEWNOŚĆ: <niska | średnia | wysoka>
- UZASADNIENIE: <2-4 zdania>
- KLUCZOWE RYZYKO: <jedno zdanie>
- DZIKA KARTA: <jeden nieoczywisty pomysł lub zastrzeżenie, jeśli masz; inaczej "brak">
```

Wymuszenie ustrukturyzowanej odpowiedzi jest kluczowe — bez tego agregacja w kroku 4
jest niewykonalna. Pole REKOMENDACJA musi być porównywalne (ten sam typ u wszystkich:
ta sama skala, ten sam zbiór opcji). Pole DZIKA KARTA celowo zbiera outliery.

### 3. Uruchom N agentów RÓWNOLEGLE

Wywołaj N agentów przez Task **w jednym kroku, równolegle** (wszystkie wywołania Task
w jednym bloku — nie czekaj na jednego przed uruchomieniem kolejnego). Każdy dostaje ten
sam kontekst i swój wariant framingu. Zbierz wszystkie N ustrukturyzowanych odpowiedzi.

Wskazówki:
- Nadaj agentom numery (Agent 1..N), by móc cytować źródła w wynikach.
- Jeśli któryś agent nie zwróci formatu, potraktuj jego odpowiedź jako nieważną
  (nie zgaduj za niego) i zanotuj to przy raporcie pewności.

### 4. Agregacja

Zbierz pola REKOMENDACJA ze wszystkich N odpowiedzi i policz:

1. **Konsensus (mode):** Zgrupuj semantycznie równoważne rekomendacje (patrz niżej:
   deduplikacja) i znajdź najliczniejszą grupę. Zapisz jej liczność, np. 7/10.
   - Pewność konsensusu: **wysoka** ≥ 70% zgodnych, **średnia** 50-69%,
     **niska / brak konsensusu** < 50%.
2. **Rozbieżności (splity):** Wypisz pozostałe grupy o liczności ≥ 2. To są realne
   kwestie sporne. Dla każdej podaj liczność i najczęstszy argument (z UZASADNIENIE).
3. **Outliery (unikalne pomysły):** Wypisz rekomendacje o liczności 1 ORAZ wszystkie
   sensowne, niepowtarzalne wpisy z pól DZIKA KARTA. To kreatywne / nietypowe sygnały
   — nie odrzucaj ich, oznacz jako "1 głos".

**Deduplikacja semantyczna:** Dwie odpowiedzi liczą się jako te same, jeśli znaczą to
samo, nawet inaczej sformułowane ("Opcja A", "wybrałbym A", "A jest najlepsza" = jedna
grupa). Łącz po znaczeniu, nie po literalnym tekście. Przy ocenach liczbowych grupuj
w przedziały (np. 7-8) zamiast wymagać identyczności.

### 5. Zaprezentuj wynik

Pokaż użytkownikowi zwięzłe podsumowanie, najlepiej w tabeli:

```
KONSENSUS:        <najczęstsza rekomendacja>   [7/10 — pewność: wysoka]
ROZBIEŻNOŚCI:     <opcja B: 2/10 — argument...>
                  <opcja C: 1/10 — argument...>
NIETYPOWE POMYSŁY:<dzika karta agenta 4: ...>
                  <dzika karta agenta 9: ...>
```

Następnie dodaj 2-3 zdania interpretacji:
- Jaka jest rekomendacja wynikająca z konsensusu i jak silny jest sygnał.
- Czy splity oznaczają, że to trudna decyzja wymagająca ludzkiego osądu.
- Który outlier wart jest rozważenia mimo pojedynczego głosu.

Zawsze podawaj poziom pewności. Jeśli konsensus < 50%, jawnie powiedz, że agenci się
nie zgadzają i decyzja wymaga dodatkowego wkładu.

## Dobre praktyki i pułapki

- **Kiedy zwiększyć N:** dla decyzji o wysokiej stawce, gdy oczekujesz wielu opcji,
  lub gdy przy N=10 nie ma jasnego mode — zwiększ do 15-20. Dla prostych tak/nie często
  wystarczy 5-7.
- **Koszt tokenów:** koszt rośnie liniowo z N. Każdy agent dostaje pełny kontekst, więc
  trzymaj wspólny kontekst zwięzłym. Nie uruchamiaj 20 agentów do trywialnego pytania.
- **Wariacje framingu, nie pytania:** różnicuj tylko perspektywę. Jeśli zmienisz samo
  pytanie, agregujesz odpowiedzi na różne pytania — wynik jest bez wartości.
- **Deduplikacja to najczęstszy błąd:** zbyt dosłowne grupowanie rozbije jeden konsensus
  na 10 "outlierów". Łącz po znaczeniu.
- **Niezależność:** agenci NIE mogą widzieć swoich odpowiedzi nawzajem — to zniszczyłoby
  stochastyczną niezależność i wprowadziło myślenie stadne. Uruchamiaj równolegle.
- **Nie nadinterpretuj outlierów:** pojedynczy głos to hipoteza, nie wniosek. Prezentuj
  je jako "warte rozważenia", nie jako fakt.

## Przykład użycia

**Wejście użytkownika:**
> "Mam wybrać stack na nowy projekt: Next.js, Remix czy SvelteKit. Zapytaj 10 agentów."

**Co robi skill:**
1. Parsuje: problem = wybór frameworka; N = 10; format = wybór jednej opcji + pewność.
2. Buduje wspólny kontekst (wymagania projektu, zespół, ograniczenia) i 10 promptów
   z rotowanym framingiem (sceptyk ryzyka, optymista wzrostu, inżynier wykonalności...).
3. Uruchamia 10 agentów równolegle, zbiera 10 ustrukturyzowanych odpowiedzi.
4. Agreguje: 7× Next.js, 2× SvelteKit, 1× Remix; dzikie karty wskazują na koszt migracji.
5. Prezentuje:
   ```
   KONSENSUS:         Next.js   [7/10 — pewność: wysoka]
   ROZBIEŻNOŚCI:      SvelteKit: 2/10 (lżejszy, lepszy DX dla małego zespołu)
                      Remix: 1/10 (lepsze wzorce data-loading)
   NIETYPOWE POMYSŁY: agent 6 — rozważ koszt rekrutacji pod każdy stack
   ```
   + interpretacja: silny konsensus za Next.js, ale split SvelteKit wart uwagi,
   jeśli zespół jest mały.
