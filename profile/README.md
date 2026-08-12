<p align="center">
  <a href="https://github.com/wellmanifest">
    <img src="https://raw.githubusercontent.com/wellmanifest/logo/main/wellmanifest.svg" alt="WellManifest" width="420">
  </a>
</p>

<p align="center">
  <strong>Jawne kontrakty. Deterministyczna walidacja. Ewolucyjne systemy.</strong>
</p>

WellManifest rozwija przenośne DSL-e, manifesty, protokoły i zasady governance,
które pomagają ludziom oraz agentom AI budować systemy w sposób możliwy do
walidacji, odtworzenia i bezpiecznej ewolucji. Semantyka i uprawnienia pozostają
zapisane w wersjonowanych kontraktach; wynik LLM może wspierać analizę, ale nie
zastępuje deterministycznych reguł ani dowodów wykonania.

## Projekty publiczne

| Projekt | Rola |
| :--- | :--- |
| [**wellm**](https://github.com/wellmanifest/wellm) | Główny protokół manifestów, wielojęzyczny runtime typowanych DSL-i i warstwa sterowania URI Process. Normalizuje wiele formatów do wspólnego modelu z walidacją i strukturalnymi diagnostykami. |
| [**dsl**](https://github.com/wellmanifest/dsl) | Standardy, kontrakty i testy zgodności dla współpracujących DSL-i. Definiuje wspólny rdzeń oraz wersjonowane profile bez wymuszania jednego monolitycznego języka. |
| [**new-project**](https://github.com/wellmanifest/new-project) | Policy-as-code, onboarding i kontrola cyklu zmian dla ludzi oraz autonomicznych agentów. Dostarcza tickety, ograniczenia intencji i fail-closed governance. |
| [**webpage.yaml**](https://github.com/wellmanifest/webpage.yaml) | Generator stron i komponentów sterowany modularnymi manifestami YAML, z dziedziczeniem szablonów oraz eksportem do wielu formatów. |
| [**logo**](https://github.com/wellmanifest/logo) | Kanoniczne zasoby identyfikacji wizualnej organizacji WellManifest. |

## Projekty dostępne dla członków organizacji

Te repozytoria zachowują ograniczoną widoczność. Odnośnik jest dostępny tylko
dla kont mających odpowiednie uprawnienia.

| Projekt | Rola |
| :--- | :--- |
| [**lifecycle**](https://github.com/wellmanifest/lifecycle) 🔒 | Deterministyczny DSL do opisywania stanów, dozwolonych przejść, wymaganych dowodów, odrzuconych operacji i stabilnych kodów diagnostycznych. |
| [**incubator**](https://github.com/wellmanifest/incubator) 🔒 | Kontrolowana przestrzeń dla propozycji, eksperymentów i kandydatów, które nie są jeszcze gotowe na samodzielny projekt produkcyjny. |

## Jak projekty współpracują

```mermaid
flowchart LR
    NP[new-project<br/>governance] --> DSL[dsl<br/>wspólne kontrakty]
    NP --> LC[lifecycle<br/>cykle i przejścia]
    DSL --> WM[wellm<br/>protokół i runtime]
    LC --> WM
    WM --> WEB[webpage.yaml<br/>manifesty aplikacyjne]
    INC[incubator<br/>propozycje i eksperymenty] --> DSL
    INC --> WM
```

- `new-project` określa, jak bezpiecznie planować, zatwierdzać i weryfikować
  zmiany.
- `dsl` i `lifecycle` standaryzują znaczenie kontraktów oraz ich cykle życia.
- `wellm` przenosi te kontrakty do wspólnego protokołu i wykonywalnego runtime.
- `webpage.yaml` pokazuje wykorzystanie modularnych manifestów w generowaniu
  aplikacji.
- `incubator` przechowuje pracę eksperymentalną do czasu uzyskania dowodów i
  decyzji o promocji.

## Zasady

- wersjonujemy kontrakty i przypinamy źródła do niezmiennych rewizji;
- walidacja deterministyczna jest źródłem prawdy dla poprawności kontraktu;
- oddzielamy propozycję, zgodę, uprawnienie, wykonanie i dowód rezultatu;
- replay pozostaje wolny od skutków ubocznych, a cofnięcie tworzy kompensujące
  zdarzenie zamiast usuwać historię;
- automatyzacja i LLM-y wspierają decyzje, ale nie tworzą samodzielnie
  autoryzacji.

Zasady współpracy i uruchamiania nowych projektów znajdują się w
[`wellmanifest/new-project`](https://github.com/wellmanifest/new-project).
