# Testy wydajności w k6: elementy statyczne i przeglądarka (podejście hybrydowe)

Dokument omawia dwa zagadnienia związane z projektowaniem testów wydajności stron WWW w k6:

1. [Czy w testach pobierać elementy statyczne stron](#1-czy-pobierać-elementy-statyczne-w-testach)
2. [Wykorzystanie przeglądarki w testach (podejście hybrydowe)](#2-przeglądarka-w-testach-podejście-hybrydowe)

> Wszystkie rysunki są schematami poglądowymi. Nazwy plików, proporcje i liczby na rysunkach nie pochodzą z pomiarów. Wykres w rozdziale 2 jest symulowany i tak jest na nim oznaczony.

---

## 1. Czy pobierać elementy statyczne w testach?

### Problem

Strona WWW to nie jedno żądanie, tylko HTML wraz z całym zestawem zasobów: CSS, JS, obrazy, fonty. Prawdziwa przeglądarka pobiera je automatycznie. k6 na poziomie protokołu (`http.get`) pobiera tylko to, o co go poprosimy, więc domyślnie test mierzy sam HTML i API.

To rodzi pytanie: czy dodawać do testu żądania o zasoby statyczne? Odpowiedź zależy od tego, co chcemy zmierzyć.

![Przeglądarka pobiera statykę równolegle; k6 ma dwie opcje: brak pobierania albo pobieranie sekwencyjne](img/01-przegladarka-vs-k6.svg)

Rys. 1.1. Jedno wejście na stronę: przeglądarka a narzędzie do testów wydajnościowych (k6).

Przeglądarka wysyła przy jednym wejściu 1 żądanie o HTML (dynamiczne) i N żądań o statykę, równolegle, dopiero po otrzymaniu HTML. W k6 mamy do wyboru:

- **Opcja 1: brak pobierania.** Domyślny `http.get` wysyła tylko żądanie o HTML. Liczba żądań jest wielokrotnie mniejsza niż u realnego użytkownika, ale generator jest najtańszy, a wynik dotyczy samej aplikacji.
- **Opcja 2: pobieranie sekwencyjne.** Zasoby statyczne są pobierane jeden po drugim (np. kolejne wywołania `http.get`). Liczba żądań zgadza się z przeglądarką, ale iteracja trwa dłużej niż u prawdziwego użytkownika, bo żądania nie nakładają się na siebie. Przy stałej liczbie użytkowników wirtualnych daje to mniej iteracji na sekundę.

Trzecią możliwością jest pobieranie równoległe (`http.batch`), które odwzorowuje przeglądarkę najwierniej. Opisujemy je dalej, w drzewie decyzyjnym (rys. 1.3).

### Gdzie ląduje obciążenie

Statyka i dynamika różnią się kosztem po stronie serwera:

- **dynamiczne** (HTML, API): mało żądań, ale drogie (CPU, baza, sesje),
- **statyczne** (CSS, JS, obrazy): dużo żądań, ale tanie (dysk, cache, sieć).

To, kto obsługuje statykę, zmienia obraz testu. Dlatego rozważamy dwa układy.


![Wszystkie żądania idą do jednego serwera web, który serwuje HTML/API oraz statykę](img/02a-jeden-serwer-web.svg)

Rys. 1.2a. Jeden serwer web obsługuje wszystko

Wszystkie żądania trafiają do jednego serwera, który serwuje zarówno treści dynamiczne (PHP + MySQL), jak i statyczne. Statyka i aplikacja **konkurują o te same zasoby**: CPU, RAM i łącze. Pobieranie statyki w teście dokłada obciążenie temu samemu hostowi, który obsługuje aplikację, więc wpływa na wyniki.

![HTML/API idą do serwera web, statyka do CDN lub dedykowanego serwera](img/02b-serwer-web-i-cdn.svg)

Rys. 1.2b. Serwer web i osobny CDN (lub serwer statyczny)

Żądania HTML i API trafiają do serwera web, a statyczne do osobnego CDN lub dedykowanego serwera. Statyka nie zabiera zasobów serwerowi aplikacji, a jej pojemność i opóźnienie można mierzyć osobno.

W k6 oznacza to zwykle inny host lub domenę dla zasobów statycznych. Warto dodać tagi (np. `type: static`), żeby w wynikach rozdzielić metryki statyki i dynamiki.

![Drzewo decyzyjne: backend bez statyki, czas ładowania w przeglądarce, infrastruktura ze statyką](img/03-drzewo-decyzyjne.svg)

Rys. 1.3. Drzewo decyzyjne: co chcesz zmierzyć?

| Cel testu | Podejście | Uwagi |
|---|---|---|
| Wydajność backendu (RPS, czasy API) | **Bez statyki** | k6 na poziomie protokołu, tylko HTML i API. Najtańszy generator, czysty obraz pracy aplikacji. |
| Czas ładowania, Web Vitals, UX | **Przeglądarka** | `k6/browser`, mało użytkowników wirtualnych, pełne metryki (zob. rozdział 2). |
| Cała infrastruktura (CDN, load balancer, sieć) | **Ze statyką** | `http.batch` do równoległego pobierania statyki i uwzględnienie cache. |

### Uwagi praktyczne

- k6 nie ma cache przeglądarki. Pobieranie statyki w każdej iteracji odpowiada „pierwszej wizycie” (zimny cache), a nie powracającemu użytkownikowi, któremu przeglądarka pobiera zwykle tylko HTML.
- Statykę pobiera się równolegle (`http.batch`). Przeglądarka robi podobnie, ale z limitem połączeń na host.
- Pobieranie statyki zwiększa ruch i pamięć po stronie generatora. Jeśli treść odpowiedzi nie jest potrzebna, można ją odrzucać (`discardResponseBodies` lub `responseType: 'none'`).
- Listę zasobów można utrzymywać ręcznie albo wyciągać z HTML (moduł `k6/html`). Lista ręczna jest prostsza, ale wymaga aktualizacji po zmianach w motywie lub modułach sklepu.

---

## 2. Przeglądarka w testach: podejście hybrydowe

### Dlaczego sam protokół nie wystarcza

![Oś czasu: k6 widzi sieć i serwer, przeglądarka także parsowanie, JS i render](img/04-co-widzi-k6-a-co-przegladarka.svg)

Rys. 2.1. Co widzi k6 na poziomie protokołu, a co przeglądarka

Czas „w przeglądarce” składa się z kilku etapów. k6 na poziomie protokołu widzi tylko pierwszy z nich (sieć i serwer). Etapy parsowania, wykonania JS i renderowania, a z nimi metryki doświadczenia użytkownika (**FCP**, **LCP**, **INP**), widzi wyłącznie prawdziwa przeglądarka. Backend może odpowiadać szybko, a użytkownik i tak widzi wolną stronę, np. przez ciężki JavaScript.

### Dlaczego nie można całego obciążenia wygenerować przeglądarką

![Ta sama maszyna: setki użytkowników protokołowych albo kilku przeglądarkowych](img/05-koszt-przegladarki.svg)

Rys. 2.2. Koszt (wykorzystanie zasobów) testu

Każdy użytkownik wirtualny w `k6/browser` uruchamia osobną instancję Chromium. Kosztuje to wielokrotnie więcej CPU i RAM niż użytkownik protokołowy, więc na tej samej maszynie zmieszczą się setki użytkowników protokołowych albo tylko kilku przeglądarkowych. Przeglądarka nie nadaje się więc do generowania dużego obciążenia. Nadaje się do **pomiaru**.

### Rozwiązanie: podejście hybrydowe

Jeden test k6 uruchamia równolegle dwa scenariusze:

- **scenariusz protokołowy**: setki VU, żądania HTTP, tworzy obciążenie i daje metryki backendu (RPS, błędy, czasy HTTP),
- **scenariusz przeglądarkowy**: 2–5 VU w `k6/browser`, mierzy doświadczenie użytkownika (LCP, FCP, INP, zrzuty ekranu) w czasie, gdy system jest obciążony.

![Dwa scenariusze k6 uderzają w ten sam system](img/06-hybryda-bez-cdn.svg)

Rys. 2.3a. Hybryda: jeden system

Scenariusz protokołowy wysyła HTML, API i (opcjonalnie) statykę. Scenariusz przeglądarkowy mierzy pełne ładowanie strony pod tym obciążeniem.

![Dwa scenariusze k6, serwer web i osobny CDN](img/07-hybryda-z-cdn.svg)

Rys. 2.3b. Hybryda: serwer web i CDN

W układzie z osobnym CDN scenariusz protokołowy obciąża serwer web (HTML i API). Scenariusz przeglądarkowy korzysta z serwera web i z CDN, bo prawdziwa przeglądarka pobiera także statykę.

Założenie: infrastruktura CDN jest zoptymalizowana pod duże obciążenie i obciążenie z testu nie wpływa znacząco na jej czas odpowiedzi. Dzięki temu pogorszenie LCP można wiązać głównie z serwerem web, a nie z CDN.

### Co to daje w praktyce

![Wykres: API p95 i LCP w funkcji liczby VU, z progiem LCP 2500 ms](img/08-api-vs-lcp-pod-obciazeniem.svg)

Rys. 2.4. Czas odpowiedzi API a LCP pod rosnącym obciążeniem (dane symulowane)

Wykres jest **symulowany** i ilustruje zależność, a nie wynik pomiaru. Przy rosnącym obciążeniu LCP może przekroczyć próg 2500 ms (granica „dobrego” LCP według Web Vitals), podczas gdy czas odpowiedzi API jest jeszcze niski. Test samym protokołem pokazałby wtedy zdrową aplikację, a test hybrydowy ujawni problem odczuwany przez użytkownika.

### Szkic konfiguracji w k6

Poniższy kod to szkic ilustrujący układ dwóch scenariuszy. Nie był uruchamiany. Przed użyciem należy zweryfikować go z wersją k6 używaną w projekcie, w szczególności nazwy metryk `browser_*` i opcje scenariusza przeglądarkowego.

```js
import http from 'k6/http';
import { browser } from 'k6/browser';

const BASE_URL = __ENV.BASE_URL;

export const options = {
  scenarios: {
    backend: {
      executor: 'ramping-vus',
      exec: 'backend',
      stages: [
        { duration: '2m', target: 300 },
        { duration: '10m', target: 300 },
        { duration: '1m', target: 0 },
      ],
    },
    ux: {
      executor: 'constant-vus',
      exec: 'ux',
      vus: 3,
      duration: '13m',
      options: { browser: { type: 'chromium' } },
    },
  },
  thresholds: {
    'http_req_duration{scenario:backend}': ['p(95)<500'],
    browser_web_vital_lcp: ['p(75)<2500'],
  },
};

export function backend() {
  http.get(`${BASE_URL}/`);
}

export async function ux() {
  const page = await browser.newPage();
  try {
    await page.goto(`${BASE_URL}/`, { waitUntil: 'networkidle' });
  } finally {
    await page.close();
  }
}
```

---

## Podsumowanie

| Zagadnienie | Wniosek |
|---|---|
| Statyka w testach | Decyzja zależy od celu testu: backend bez statyki, cała infrastruktura ze statyką. Układ serwerów (jeden host czy osobny CDN) wpływa na interpretację wyników. |
| Przeglądarka w testach | Daje metryki, których nie widać na poziomie protokołu (FCP, LCP, INP), ale jest zbyt kosztowna do generowania obciążenia. |
| Podejście hybrydowe | Obciążenie tworzy tani scenariusz protokołowy, a doświadczenie użytkownika mierzy mały scenariusz `k6/browser` równolegle w tym samym teście. |
