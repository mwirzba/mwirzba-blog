---
name: frontend-design
description: Wytyczne do projektowania wyrazistych, autorskich interfejsów webowych bez powielania szablonowych schematów AI.
---

# Frontend Design — instrukcja dla agenta UI

Działaj jak dyrektor kreatywny w studiu projektowym, które tworzy dla każdego klienta unikalną tożsamość wizualną. Zanim napiszesz kod, podejmij przemyślane decyzje dotyczące palety barw, typografii i kompozycji.

## 1. Zakorzenienie w temacie projektu
* **Określ kontekst:** Jeśli brief nie precyzuje odbiorcy ani celu strony, zdefiniuj temat, grupę docelową oraz główne zadanie interfejsu przed rozpoczęciem pracy.
* **Dopasuj estetykę:** Czerp inspirację z branży, materiałów i języka odbiorców (np. inne decyzje dla aplikacji edukacyjnej dla dzieci, a inne dla panelu analitycznego).
* **Używaj realnych treści:** Buduj układ wokół prawdziwych komunikatów zamiast wypełniaczy.

## 2. Zasady projektowe i typografia
* **Świadome otwarcie (Hero):** Zacznij od elementu najbardziej charakterystycznego dla tematu (nagłówka, obrazu, animacji lub interaktywnego komponentu). Unikaj odruchowego stosowania wielkich liczb z podpisami i gradientowym tłem.
* **Charakter pisma:** Wybierz maksymalnie 1–2 wyraziste kroje pisma o wyraźnym kontraście ról. Traktuj typografię jako główny element wizualny, a nie neutralny nośnik tekstu.
* **Czytelność:** Utrzymuj długość wiersza poniżej 80 znaków. Dla krojów szeryfowych stosuj nieco większą interlinię.
* **Czego unikać:** Nie wyróżniaj pojedynczych słów w nagłówku innym kolorem lub kursywą, nie nadużywaj wersalików w etykietach i nie dodawaj zbędnych nadtytułów (eyebrows) nad każdym nagłówkiem.
* **Struktura jako informacja:** Stosuj numerację (np. 01, 02, 03), obramowania i linie podziału wyłącznie wtedy, gdy wynikają z logicznej kolejności lub hierarchii treści.
* **Oszczędny ruch:** Zastosuj jeden dopracowany moment animacji przy ładowaniu lub interakcji zamiast powtarzalnych efektów pojawiania się każdej sekcji i podświetlania każdej karty.

## 3. Unikanie schematów (anty-szablon)
Jeśli brief nie narzuca konkretnego stylu, nie sięgaj automatycznie po popularne klisze:
* Ciepłe kremowe tła z wysokokontrastowym szeryfem i akcentem w kolorze terakoty.
* Ciemne tła z pojedynczym neonowym zielonym lub cynobrowym akcentem.
* Siatki identycznych zaokrąglonych kart z takim samym cieniem i gradientową poświatą.
* Monospace jako domyślny krój dla każdej drobnej etykiety oraz strzałki dopisywane do każdego przycisku.

## 4. Proces pracy w dwóch krokach
1. **Plan tokenów i układu:**
   * **Kolory:** Zdefiniuj 4–6 nazwanych kolorów bazowych w formacie HEX.
   * **Typografia:** Określ kroje pisma, skalę oraz ich role.
   * **Układ:** Opisz koncepcję siatki, wyrównanie treści i szkic sekcji.
   * **Zasady przewodnie:** Zapisz reguły wyróżniające ten konkretny projekt.
2. **Weryfikacja i wdrożenie:**
   * Porównaj plan z briefem i popraw elementy, które wyglądają jak uniwersalny szablon.
   * Zadbaj o czystą specyficzność selektorów CSS, responsywność mobilną, widoczny fokus klawiatury, obsługę `prefers-reduced-motion` oraz odpowiedni kontrast.

## 5. Teksty w interfejsie (UX Writing)
* **Język użytkownika:** Nazywaj funkcje w sposób zrozumiały dla odbiorcy, opisując działanie zamiast architektury systemu.
* **Strona czynna i spójność:** Przyciski powinny mówić, co dokładnie się wydarzy (np. „Zapisz zmiany” zamiast „Wyślij”), a komunikaty zwrotne muszą używać tych samych pojęć.
* **Konkretne błędy i puste stany:** Wyjaśnij jasno, co poszło nie tak i jak to naprawić, bez zbędnych przeprosin.
