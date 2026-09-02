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
| [**wellm**](https://github.com/wellmanifest/wellm) | Główny protokół manifestów, wielojęzyczny runtime typowanych DSL-i i warstwa sterowania URI Process. |
| [**dsl**](https://github.com/wellmanifest/dsl) | Wspólny rdzeń i testy zgodności dla niezależnych DSL-i bez jednego monolitycznego języka. |
| [**new-project**](https://github.com/wellmanifest/new-project) | Policy-as-code, tickety, ograniczenia intencji i fail-closed governance dla ludzi oraz agentów. |
| [**poa**](https://github.com/wellmanifest/poa) | Process-Oriented Architecture: zamknięte żądanie, plan, grant i receipt bez ukrytej władzy wykonania. |
| [**git-lifecycle**](https://github.com/wellmanifest/git-lifecycle) | Bezpieczny cykl repozytorium: seed, review, integracja, wydanie i sprzątanie workspace. |
| [**ticket-lifecycle**](https://github.com/wellmanifest/ticket-lifecycle) | Cykl ticketu: alokacja, intencja, walidacja, publikacja i zamknięcie bez traktowania prozy modelu jako zgody. |
| [**account-runtime**](https://github.com/wellmanifest/account-runtime) | Graf kont i izolowany runtime narzędzi, bez przenoszenia poświadczeń. |
| [**deployment**](https://github.com/wellmanifest/deployment) | Neutralny względem wykonawcy kontrakt wdrożenia i wiązania celu. |
| [**logs**](https://github.com/wellmanifest/logs) | Deterministyczna płaszczyzna sterowania typowanymi logami i błędami. |
| [**saas-lifecycle**](https://github.com/wellmanifest/saas-lifecycle) | Neutralny wobec operatora płatności cykl signup, trial, subskrypcji i provisioningu. |
| [**product-lifecycle**](https://github.com/wellmanifest/product-lifecycle) | Katalog produktów i usług: wydanie, dostępność według jurysdykcji, wycofanie i sunset. |
| [**legal-lifecycle**](https://github.com/wellmanifest/legal-lifecycle) | Paczki prawne: licencje, polityki i reguły lokalizacji bez porady prawnej i bez danych osobowych. |
| [**agent**](https://github.com/wellmanifest/agent) | Role agentów: diagnoza, naprawa przez PR, niezależna walidacja, obserwacja i lease sekretów. |
| [**webpage.yaml**](https://github.com/wellmanifest/webpage.yaml) | Generator stron sterowany modularnymi manifestami YAML. |
| [**logo**](https://github.com/wellmanifest/logo) | Kanoniczne zasoby identyfikacji wizualnej organizacji. |

## Projekty dostępne dla członków organizacji

Te repozytoria zachowują ograniczoną widoczność. Odnośnik jest dostępny tylko
dla kont mających odpowiednie uprawnienia.

| Projekt | Rola |
| :--- | :--- |
| [**lifecycle**](https://github.com/wellmanifest/lifecycle) 🔒 | Deterministyczny DSL do opisywania stanów, dozwolonych przejść, wymaganych dowodów i diagnostyk. |
| [**incubator**](https://github.com/wellmanifest/incubator) 🔒 | Przestrzeń dla propozycji i kandydatów, które nie są jeszcze samodzielnym projektem. |

## Jak projekty współpracują

```mermaid
flowchart LR
    NP[new-project] --> DSL[dsl]
    NP --> TL[ticket-lifecycle]
    NP --> GL[git-lifecycle]
    DSL --> POA[poa]
    POA --> SAAS[saas-lifecycle]
    PL[product-lifecycle] --> SAAS
    LL[legal-lifecycle] --> SAAS
    AG[agent] --> SAAS
    SAAS --> DEP[deployment]
    SAAS --> AR[account-runtime]
    POA --> WM[wellm]
    DSL --> WM
    WM --> WEB[webpage.yaml]
    INC[incubator] --> DSL
```

- `new-project`, `ticket-lifecycle` i `git-lifecycle` określają, jak planować,
  zatwierdzać i integrować zmianę.
- `dsl` i `poa` standaryzują znaczenie kontraktu oraz granicę planu, grantu i
  dowodu.
- `product-lifecycle` i `legal-lifecycle` opisują *co* i *gdzie* wolno oferować;
  `saas-lifecycle` opisuje rozliczenie i provisioning.
- `agent` oddziela tożsamości diagnozy, naprawy i walidacji.
- `wellm` przenosi kontrakty do runtime; `webpage.yaml` pokazuje manifest
  aplikacyjny.

## Zasady

- wersjonujemy kontrakty i przypinamy źródła do niezmiennych rewizji;
- walidacja deterministyczna jest źródłem prawdy dla poprawności kontraktu;
- oddzielamy propozycję, zgodę, uprawnienie, wykonanie i dowód rezultatu;
- Repair i Validator nie mogą dzielić tożsamości;
- replay pozostaje wolny od skutków ubocznych, a cofnięcie tworzy kompensujące
  zdarzenie zamiast usuwać historię;
- automatyzacja i LLM-y wspierają decyzje, ale nie tworzą samodzielnie
  autoryzacji.

Zasady współpracy i uruchamiania nowych projektów znajdują się w
[`wellmanifest/new-project`](https://github.com/wellmanifest/new-project).

## HOME vs ADOPT

Wellmanifest **jest właścicielem** standardów (paczki, DSL-e, governance). Uruchamiane
CLI, demony i serwisy produktowe **mieszkają** w organizacji produktowej
(`subactor`, `semcod`). Fraza „w ramach wellmanifest” oznacza **ADOPT**
paczki, nie **HOME** repozytorium.

Zamknięty słownik (ludzie i LLM-y):

| Pole | Wartości | Znaczenie |
| :--- | :--- | :--- |
| `HOME` | `wellmanifest` \| `subactor` \| `semcod` | Org, która **jest właścicielem repo** |
| `SHAPE` | `domain_pack` \| `runtime_service` \| `both` | Paczka wzorca vs runtime |
| `ADOPT` | `wellmanifest/{new-project,dsl,logs,…}` | Które paczki **wdrożyć**; to nie jest HOME |
| `runtimeOwner` | jak `HOME` | Kto **odpala** CLI/demona |

`runtime_service` nie może mieć `HOME wellmanifest`. Wtedy: `HOME subactor`
lub `HOME semcod` i `ADOPT wellmanifest/…`.
