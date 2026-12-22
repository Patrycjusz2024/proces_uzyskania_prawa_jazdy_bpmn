# Proces uzyskiwania prawa jazdy kategorii B - BPMN 2.0

## Opis projektu

Projekt przedstawia kompleksowy model procesu uzyskiwania prawa jazdy kategorii B, opracowany w środowisku ADONIS z wykorzystaniem notacji BPMN 2.0.

Model uwzględnia perspektywę kandydata na kierowcę, organów samorządowych, ośrodków szkolenia kierowców oraz jednostek egzaminacyjnych.

## Zakres projektu

- Weryfikacja warunków formalnych kandydata.
- Przeprowadzenie badań lekarskich.
- Przygotowanie i weryfikacja dokumentacji.
- Nadanie numeru PKK.
- Realizacja szkolenia teoretycznego i praktycznego.
- Przeprowadzenie egzaminów państwowych.
- Obsługa płatności i wydanie prawa jazdy.

## Struktura projektu

Projekt obejmuje trzy wzajemnie powiązane modele:

| Model BPMN 2.0 | Przebieg procesu, czynności, zdarzenia, ścieżki alternatywne i zależności między uczestnikami.
| Model środowiska pracy | Jednostki organizacyjne, role, wykonawcy i zakresy odpowiedzialności.
| Model danych (dokumentów) | Dokumenty wykorzystywane w procesie oraz ich powiązania z czynnościami.

## Zastosowane rozwiązania techniczne

- Baseny i tory (Pools and Lanes)
- Bramki wykluczające i równoległe (XOR, AND)
- Przepływy sekwencji i komunikatów (Sequence Flows, Message Flows)
- Zdarzenia (Events)
- Zadania typu User Task, Manual Task i Service Task
- Obiekty danych (Data Objects)
- Pętle procesowe
- Obsługa wyjątków i ścieżek alternatywnych
- Integracja modeli procesowych, organizacyjnych i danych

## Wartość analityczna projektu

Model uwzględnia nie tylko podstawowy przebieg procesu, lecz również scenariusze alternatywne, niekompletną dokumentację, procedury wyjaśniające oraz ponowne podejścia do egzaminów.

Takie podejście umożliwia analizę zależności procesowych, identyfikację potencjalnych wąskich gardeł oraz ocenę wpływu wyjątków na przebieg procesu.

## Technologie i narzędzia

- ADONIS
- BPMN 2.0
- Business Process Modeling
- Organizational Modeling
- Data Modeling

## Źródła

- [Portal Gov.pl – Uzyskaj prawo jazdy](https://www.gov.pl/web/gov/uzyskaj-prawo-jazdy)
- [Ministerstwo Infrastruktury – Jak uzyskać prawo jazdy](https://www.gov.pl/web/infrastruktura/jak-uzyskac-prawo-jazdy)

## Autorzy

- Patrycjusz Śnieg
- Natalia Konieczna

Uniwersytet Ekonomiczny w Poznaniu  
Kierunek: Informatyka i ekonometria  
Przedmiot: Modelowanie procesów biznesowych  
Czerwiec 2026
