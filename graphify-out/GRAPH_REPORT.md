# Graph Report - ProjektowanieOprogramowania  (2026-11-27)

## Corpus Check
- Corpus is ~2,413 words - fits in a single context window. You may not need a graph.

## Summary
- 422 nodes · 596 edges · 14 communities
- Extraction: 89% EXTRACTED · 11% INFERRED · 0% AMBIGUOUS · INFERRED: 63 edges (avg confidence: 0.82)
- Token cost: 702,236 input · 0 output

## Community Hubs (Navigation)
- UCFL Use-Case Language
- Use-Case Model (Lecture 5)
- Game Rental Project E1
- GUI Design Patterns
- Component & Deployment Diagrams
- Course Intro & Literature
- System Requirements Analysis
- UI Prototyping & Tools
- Architectural Mechanisms & Persistence
- GRASP & SOLID Principles
- Stakeholders & Vision Document
- Lifecycle & Design Phases
- Requirements Classification
- Software Engineering Quality

## God Nodes (most connected - your core abstractions)
1. `Glossary (Slownik pojec)` - 21 edges
2. `UCFL Metamodel (Abstract Syntax)` - 17 edges
3. `Projektowanie oprogramowania - Wykład 1: Wprowadzenie` - 14 edges
4. `Prototyp interfejsu użytkownika` - 13 edges
5. `Action` - 12 edges
6. `GUI (Graphical User Interface)` - 12 edges
7. `A Reusability-Oriented Use-Case Model Specification Language` - 11 edges
8. `Narzędzia do budowy prototypów` - 11 edges
9. `Vision (Wizja)` - 10 edges
10. `Diagram rozmieszczenia (Deployment diagram)` - 10 edges

## Surprising Connections (you probably didn't know these)
- `Stage I Results: Vision, Glossary, Domain Model and Business Rules (Game Rental System)` --references--> `Piotr Zabawa`  [INFERRED]
  graphify-out/converted/E1_Piotr-Piotrowski_Jakub-Bogacz_Karol-Kosmala_a8d42311.md → A Reusability-Oriented Use-Case Model.pdf
- `Postconditions section` --semantically_similar_to--> `Preconditions and Postconditions`  [INFERRED] [semantically similar]
  Use-Case specification-template.txt → A Reusability-Oriented Use-Case Model.pdf
- `Preconditions section` --semantically_similar_to--> `Preconditions and Postconditions`  [INFERRED] [semantically similar]
  Use-Case specification-template.txt → A Reusability-Oriented Use-Case Model.pdf
- `Basic Flow (numbered steps)` --semantically_similar_to--> `Main Flow`  [INFERRED] [semantically similar]
  Use-Case specification-template.txt → A Reusability-Oriented Use-Case Model.pdf
- `Alternative Flows (A, B, ...)` --semantically_similar_to--> `Alternative Flow`  [INFERRED] [semantically similar]
  Use-Case specification-template.txt → A Reusability-Oriented Use-Case Model.pdf

## Hyperedges (group relationships)
- **UCFL reusability mechanisms at step, range and subflow granularity** — a_reusability_oriented_use_case_model_reference_action, a_reusability_oriented_use_case_model_reference_to_step, a_reusability_oriented_use_case_model_reference_to_range, a_reusability_oriented_use_case_model_reference_to_subflow, a_reusability_oriented_use_case_model_subflow [EXTRACTED 1.00]
- **UCFL interruption handling at model, use-case and flow scope** — a_reusability_oriented_use_case_model_interruptible_region, a_reusability_oriented_use_case_model_use_case_model_interruptible_region, a_reusability_oriented_use_case_model_use_case_interruptible_region, a_reusability_oriented_use_case_model_flow_interruptible_region, a_reusability_oriented_use_case_model_event [EXTRACTED 1.00]
- **Game copy lifecycle: reservation, rental, return and status changes** — graphify_out_converted_e1_piotr_piotrowski_jakub_bogacz_karol_kosmala_a8d42311_game_copy, graphify_out_converted_e1_piotr_piotrowski_jakub_bogacz_karol_kosmala_a8d42311_copy_status, graphify_out_converted_e1_piotr_piotrowski_jakub_bogacz_karol_kosmala_a8d42311_reservation, graphify_out_converted_e1_piotr_piotrowski_jakub_bogacz_karol_kosmala_a8d42311_rental, graphify_out_converted_e1_piotr_piotrowski_jakub_bogacz_karol_kosmala_a8d42311_return, graphify_out_converted_e1_piotr_piotrowski_jakub_bogacz_karol_kosmala_a8d42311_rb_05_operation_consistency [INFERRED 0.85]
- **Analogia faz projektowania: budownictwo vs informatyka (wstępny / architektury / szczegółowy)** — wyk1_projekt_wstepny_koncepcyjny, wyk1_projekt_budowlany, wyk1_projekt_wykonawczy, wyk1_projekt_wstepny_architektura_systemu, wyk1_projekt_architektury_oprogramowania, wyk1_projekt_szczegolowy [EXTRACTED 1.00]
- **Zawartość dokumentu wizji (udziałowcy, definicja problemu, cechy, granice systemu, pozycjonowanie)** — wyk2_dokument_wizji, wyk2_udzialowiec, wyk2_definicja_problemu, wyk2_cecha_systemu, wyk2_definicja_granic_systemu, wyk2_pozycjonowanie_produktu [EXTRACTED 1.00]
- **Kategorie reguł biznesowych wg von Halle** — wyk2_von_halle, wyk2_terminy, wyk2_fakty, wyk2_reguly, wyk2_ograniczenia_struktury, wyk2_ograniczenia_operacji, wyk2_wyzwalacze, wyk2_wnioski, wyk2_obliczenia [EXTRACTED 1.00]
- **Łańcuch artefaktów wymagań: żądania udziałowców -> cechy systemu -> wymagania na system -> wymagania na oprogramowanie** — wyk3_zadania_udzialowcow, wyk3_cechy_systemu, wyk3_wymagania_na_system, wyk3_wymagania_na_oprogramowanie, wyk3_dokument_wizji, wyk3_diagram_wymagan, wyk3_model_przypadkow_uzycia, wyk3_specyfikacja_dodatkowa [EXTRACTED 1.00]
- **Zależności między wymaganiami w diagramie wymagań SysML** — wyk3_diagram_wymagan, wyk3_zaleznosc_kompozycja, wyk3_zaleznosc_derive, wyk3_zaleznosc_satisfy [EXTRACTED 1.00]
- **Elementy architektury systemu kontroli wejść z alokacją wymagań** — wyk4_system_kontroli_wejsc, wyk4_aplikacja, wyk4_czytnik_kart, wyk4_baza_danych, wyk4_zamek, wyk4_sterowniki, wyk4_alokacja_wymagan [EXTRACTED 1.00]
- **Relacje UML na diagramie przypadków użycia** — wyk5_communication_path, wyk5_relacja_dziedziczenia_aktorow, wyk5_relacja_dziedziczenia_przypadkow, wyk5_relacja_include, wyk5_relacja_extend [EXTRACTED 1.00]
- **Struktura specyfikacji przypadku użycia** — wyk5_specyfikacja_przypadku_uzycia, wyk5_scenariusz_glowny, wyk5_przeplyw_alternatywny, wyk5_przeplyw_wyjatkowy [EXTRACTED 1.00]
- **Priorytetyzacja wymagań i wyznaczenie linii bazowej** — wyk5_nadawanie_priorytetow, wyk5_atrybuty_wymagan, wyk5_zakres_przedsiewziecia, wyk5_linia_bazowa_wymagan [EXTRACTED 1.00]
- **Ogólne zasady projektowania GUI** — wyk6_zasada_jasnosc, wyk6_zasada_zgodnosc, wyk6_zasada_zrozumialosc, wyk6_zasada_konfigurowalnosc, wyk6_zasada_kontrola, wyk6_zasada_spojnosc, wyk6_zasada_przebaczenie, wyk6_zasada_odtwarzanie, wyk6_zasada_prostota, wyk6_zasada_wydajnosc [EXTRACTED 1.00]
- **Wzorce UI dla aplikacji (web)** — wyk6_master_detail, wyk6_search_results, wyk6_filter_dataset, wyk6_dashboard, wyk6_arkusze, wyk6_formularze, wyk6_input_feedback [EXTRACTED 1.00]
- **Cele budowy prototypu interfejsu** — wyk6_prototyp_interfejsu, wyk6_model_przypadkow_uzycia, wyk6_analiza_wymagan, wyk6_testy_uzytecznosci, wyk6_cykl_sketch_prototype_test [EXTRACTED 1.00]
- **Zasady GRASP (Larman)** — wyk9_grasp, wyk9_ekspert, wyk9_tworzacy, wyk9_wysoka_kohezja, wyk9_luzne_powiazania, wyk9_kontroler, wyk9_polimorfizm, wyk9_ukrywanie_zmiennosci [EXTRACTED 1.00]
- **Zasady projektowania wg Martina (SRP, OCP, LSP, DIP, ISP)** — wyk9_robert_martin, wyk9_srp, wyk9_ocp, wyk9_lsp, wyk9_dip, wyk9_isp [EXTRACTED 1.00]
- **Kolaboracja JDBC CRUD (PersistencyClient -> DBClass -> PersistentClass / java.sql)** — wyk9_jdbc_persistency_example, wyk9_dbclass, wyk9_persistentclass, wyk9_java_sql [EXTRACTED 1.00]

## Communities (14 total, 0 thin omitted)

### Community 0 - "UCFL Use-Case Language"
Cohesion: 0.06
Nodes (56): Action, Actor Choice Action, Adolph et al. - Patterns for Effective Use Cases, Alternative Flow, Bogumila Hnatkowska, Buying Use-Case Model Example, Casual Action, Cockburn - Writing Effective Use-Cases (+48 more)

### Community 1 - "Use-Case Model (Lecture 5)"
Cohesion: 0.06
Nodes (44): Aktor, Atrybuty wymagań (Status, Korzyść, Priorytet, Wysiłek, Ryzyko, Stabilność), Bogumiła Hnatkowska, CFP (COSMIC Function Points) - miara złożoności, Ścieżka komunikacji aktor-przypadek użycia, Dedykowany portal zwinnego projektu w rozproszonym geograficznie zespole (S. Niewolik), Diagram aktywności, Diagram przypadków użycia (UML) (+36 more)

### Community 2 - "Game Rental Project E1"
Cohesion: 0.09
Nodes (36): Piotr Zabawa, Business Rules RB-01..RB-29, Control Item (Pozycja kontroli), Copy Status (available, reserved, rented, unavailable), Customer Account (Konto klienta), Discrepancy Protocol (Protokol rozbieznosci), Stage I Results: Vision, Glossary, Domain Model and Business Rules (Game Rental System), Domain Model (Model domenowy) (+28 more)

### Community 3 - "GUI Design Patterns"
Cohesion: 0.05
Nodes (27): Wzorzec Arkusze (nagłówki, paginacja, sortowanie, filtrowanie), CLI (Command Line Interface), Wzorzec Dashboard (tablica rozdzielcza), Wzorzec Filter dataset, Wzorzec Formularze, GUI (Graphical User Interface), HCI (Human-Computer Interaction), Wzorzec Input Feedback (walidacja formularzy) (+19 more)

### Community 4 - "Component & Deployment Diagrams"
Cohesion: 0.07
Nodes (35): Architektura (definicja), Artefakt (Artifact), Przykład: ASON/GMPLS architecture testbed (SCS, CCS, RT), Specyfikacja komponentu z perspektywy białej skrzynki, Specyfikacja komponentu z perspektywy czarnej skrzynki, Diagram komponentów, Diagram rozmieszczenia (Deployment diagram), Interfejs (dostarczany / wymagany) (+27 more)

### Community 5 - "Course Intro & Literature"
Cohesion: 0.09
Nodes (33): dr inż. Bogumiła Hnatkowska (wykładowca), Eclipse / NetBeans, JDepend (opcja), Wrycza, Marcinkowski, Wyrzykowski - Język UML 2.0 w modelowaniu systemów informatycznych (Helion 2006), Dubielewicz, Hnatkowska, Huzar, Tuzinkiewicz - Metodyka QUAD (PWR 2010), Narzędzia CASE, Oprogramowanie (programy, struktury danych, dokumentacja), Oprogramowanie a system (diagram: systemy komputerowe, sprzęt, docelowe oprogramowanie i dane, środowisko) (+25 more)

### Community 6 - "System Requirements Analysis"
Cohesion: 0.09
Nodes (31): Wykład 3: Analiza wymagań na system, Bogumiła Hnatkowska, Cechy systemu (System features), Charakterystyka specyfikacji wymagań (kompletna, spójna, poprawna, jednoznaczna, wykonywalna, weryfikowalna, śladowalna), Diagram wymagań (Requirement diagram), Dokument wizji, Metody specyfikowania wymagań na system (język naturalny, tablice decyzyjne, diagramy), Model przypadków użycia (+23 more)

### Community 7 - "UI Prototyping & Tools"
Cohesion: 0.07
Nodes (32): Analiza wymagań na oprogramowanie, Axure RP Pro, Balsamiq, Bogumiła Hnatkowska, Cleverlance Petra, Denim, Dokładność prototypu (duża/mała), Encyklopedia PWN (+24 more)

### Community 8 - "Architectural Mechanisms & Persistence"
Cohesion: 0.10
Nodes (19): Bogumiła Hnatkowska, Larman, DBClass (rola), Grupa współdziałania (kolaboracja z parametrami generycznymi), java.sql (DriverManager, Connection, Statement, ResultSet), Example: Persistency: RDBMS: JDBC (Create/Read/Update/Delete), Przykład: logowanie do systemu (PMain, PConsole, CActioner, MBroker, FConnection, FReader, FWriter), Mastering Object Oriented Analysis and Design with UML (Rational Software, 2003) (+11 more)

### Community 9 - "GRASP & SOLID Principles"
Cohesion: 0.11
Nodes (5): Policy / Mechanism / Utility Layer (przykład DIP), Martin, Przykład POS: Sale / SalesLineItem / ProductSpecification / Register / Payment, Shape.DrawShape (przykład złego projektu - switch po ShapeType), Timer / TimerClient / Door / TimedDoor (przykład ISP)

### Community 10 - "Stakeholders & Vision Document"
Cohesion: 0.16
Nodes (18): Klient, Proces definicji wymagań udziałowców, Strony zainteresowane oprogramowaniem (Klient, Użytkownik końcowy, Wytwórca), Użytkownik końcowy, Wytwórca, Wizja - Analiza problemu, Burza mózgów, Cecha (własność) systemu (+10 more)

### Community 11 - "Lifecycle & Design Phases"
Cohesion: 0.15
Nodes (17): Cykl życia oprogramowania, Fazy projektowania budynku (budownictwo), ISO 12207 - procesy cyklu życia oprogramowania, Model cyklu życia oprogramowania, PMBOK, Proces analizy wymagań na oprogramowanie, Proces analizy wymagań na system, Proces projektowania architektonicznego (oprogramowania) (+9 more)

### Community 12 - "Requirements Classification"
Cohesion: 0.20
Nodes (11): ISO 25030, ISO 9126 - charakterystyki jakości, Klasyfikacja wymagań, Model FURPS, Obszary wymagań (funkcje, czynnik ludzki, interfejsy, wydajność, środowisko fizyczne, dane, dokumentacja, bezpieczeństwo), Przykład wymagań: system egzaminacyjny (pytania, specyfikacja egzaminu, progi punktacji), Wymagania funkcjonalne, Wymagania jakościowe (niefunkcjonalne) (+3 more)

### Community 13 - "Software Engineering Quality"
Cohesion: 0.40
Nodes (4): Inżynieria oprogramowania, Oprogramowanie dobrej jakości (zaspokaja potrzeby, niezawodne, użyteczne, efektywne, łatwe w pielęgnacji), Project Resolution History 1994-2000 (wykres; 2009: 32% succeeded, 44% challenged, 24% failed), SWEBOK - Software Engineering Body of Knowledge

## Ambiguous Edges - Review These
- `Dedykowany portal zwinnego projektu w rozproszonym geograficznie zespole (S. Niewolik)` → `Przykład modelu przypadków użycia (PU001-PU007)`  [AMBIGUOUS]
  wyk5.pdf · relation: conceptually_related_to
- `Kontrolki wprowadzania 1 linii tekstu` → `UX Guide for Windows 7 and Windows Vista (2010)`  [AMBIGUOUS]
  wyk6.pdf · relation: references

## Knowledge Gaps
- **115 isolated node(s):** `Bogumila Hnatkowska`, `Software Requirements Specification (SRS)`, `Actor Choice Action`, `Casual Action`, `Final Action` (+110 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 129 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `A Reusability-Oriented Use-Case Model Specification Language` connect `UCFL Use-Case Language` to `Game Rental Project E1`?**
  _High betweenness centrality (0.031) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Prototyp interfejsu użytkownika` (e.g. with `Java Look and Feel Design Guidelines (2001)` and `Prototyp`) actually correct?**
  _`Prototyp interfejsu użytkownika` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Bogumila Hnatkowska`, `Software Requirements Specification (SRS)`, `Actor Choice Action` to the rest of the system?**
  _115 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `UCFL Use-Case Language` be split into smaller, more focused modules?**
  _Cohesion score 0.055051421657592255 - nodes in this community are weakly interconnected._
- **Why does `Piotr Zabawa` connect `Game Rental Project E1` to `UCFL Use-Case Language`?**
  _High betweenness centrality (0.026) - this node is a cross-community bridge._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `Dedykowany portal zwinnego projektu w rozproszonym geograficznie zespole (S. Niewolik)` and `Przykład modelu przypadków użycia (PU001-PU007)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `Kontrolki wprowadzania 1 linii tekstu` and `UX Guide for Windows 7 and Windows Vista (2010)`?**
  _Edge tagged AMBIGUOUS (relation: references) - confidence is low._