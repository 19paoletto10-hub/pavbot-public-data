Google ujawnił kradzież kodu dwóch modeli Gemini, Grecja szykuje blokadę kont osób poniżej piętnastego roku życia, a liderzy największych laboratoriów sztucznej inteligencji mają stanąć przed Kongresem. Do tego Anthropic wyłączył ukryty test kontroli urządzeń, a Alibaba wypuściła nowe modele głosowe. Jest trzydziesty grudnia dwa tysiące dwudziestego szóstego roku. W tym odcinku sprawdzamy nie tylko, co ogłoszono, ale też co już działa, a co dopiero będzie testowane.

---

Najważniejsza wiadomość dotyczy zaplecza, którego użytkownik zwykle nie widzi. Według raportu Alphabetu złożonego amerykańskiej Komisji Papierów Wartościowych dwudziestego dziewiątego grudnia, w dniach dwudziestego czwartego i dwudziestego piątego grudnia napastnik wszedł do testowego środowiska Google Cloud. Wykorzystał problem związany z poświadczeniem pracownika i skopiował kod dwóch modeli Gemini: Hydrogen oraz Carbon.

Associated Press potwierdziła, że Google nie znalazł śladów dostępu do danych klientów, danych treningowych ani niewydanych modeli. Produkty działają normalnie. To ważne rozróżnienie: nie mówimy o wycieku rozmów użytkowników ani o przejęciu publicznego asystenta. Mówimy o utracie części własności intelektualnej z odseparowanego środowiska, które miało służyć do testowania modeli.

Sama kradzież kodu nie dowodzi, że napastnik może uruchomić Gemini, odtworzyć jego parametry albo wykorzystać konta klientów. Kod może jednak ujawnić architekturę, zależności i słabe punkty procesu budowy. Raport nie podaje, ile plików skopiowano, jak długo trwał dostęp ani czy pobrano wagi modeli. Nie znamy też sprawcy. AP podaje, że Google współpracuje z organami ścigania, ale jego tożsamość nie została niezależnie ustalona.

Mechanizm tego incydentu jest ważniejszy niż sama nazwa modelu. Bezpieczeństwo sztucznej inteligencji nie kończy się na filtrze w gotowej aplikacji. Obejmuje konta pracowników, tokeny, logi eksportu, środowiska testowe i kopie artefaktów. Jeśli napastnik nie musi przebić się przez publiczną usługę, wystarczy mu zbyt szerokie uprawnienie w miejscu pomocniczym. Najbliższym sprawdzianem będzie to, czy Google opublikuje dodatkowe informacje o czasie dostępu i zmianach w kontroli poświadczeń.

Dla użytkownika nie wynika z tego dziś polecenie resetowania danych. Dla zespołów tworzących modele wynika konkretna lekcja: kod, testy i narzędzia pomocnicze trzeba chronić tak samo konsekwentnie jak gotowy produkt. Google mówi o braku dostępu do danych klientów, więc nie należy przedstawiać sprawy jako katastrofy dla wszystkich użytkowników. Nie jest to jednak zdarzenie bez konsekwencji, bo formalne zgłoszenie do regulatora pokazuje, że spółka uznała incydent za istotny.

Warto też oddzielić trzy poziomy szkody. Pierwszy to operacyjne bezpieczeństwo konta pracownika. Drugi to własność intelektualna, czyli to, co można wywnioskować z kodu. Trzeci to przewaga konkurencyjna, bo skopiowane rozwiązania mogą skrócić drogę innym zespołom. Żaden z tych poziomów nie oznacza automatycznie przejęcia usługi, ale każdy wymaga innej odpowiedzi i innych dowodów.

---

Od pierwszego stycznia Grecja chce zmienić sposób, w jaki platformy społecznościowe sprawdzają wiek. Associated Press i Euronews podały dwudziestego dziewiątego grudnia, że osoby poniżej piętnastego roku życia mają tracić konta w głównych serwisach, między innymi na Facebooku, Instagramie i TikToku. Według opisu regulacji obejmowane są też wybrane funkcje YouTube i Snapchata, a zwykłe oglądanie wideo oraz platforma X są poza tym mechanizmem.

Weryfikacja ma działać przez rządową aplikację Kids Wallet. Kod QR ma potwierdzić wiek bez przekazywania platformie pełnych danych osobowych. Firmy będą musiały dezaktywować konta i raportować skalę działania, a kara za niewykonanie obowiązku może sięgać sześciu procent globalnych przychodów. To przenosi ciężar z rodzica na platformę, która ma wykazać, że kontroluje dostęp.

Rząd uzasadnia przepisy ochroną dzieci przed usługami zaprojektowanymi wokół ciągłego przewijania i uwagi. Krytycy, cytowani przez AP, wskazują na doświadczenia Australii: część młodych osób może nie zniknąć z internetu, tylko przenieść się do mniej widocznych kanałów. Pierwszym sprawdzianem będzie pierwszy stycznia i dane o dezaktywowanych kontach. Dopiero monitoring co dwa tygodnie pokaże, czy system działa, ale nie rozstrzygnie sam, czy dzieci są dzięki niemu bezpieczniejsze.

Technicznie najtrudniejsze będzie nie samo odczytanie wieku, lecz obsługa wyjątków. Platforma musi rozpoznać konto założone wcześniej, dziecko korzystające z danych rodzica i osobę, która próbuje obejść blokadę. Jeśli rodzina dostanie tylko komunikat o dezaktywacji, system będzie skuteczny formalnie, ale niekoniecznie ochronnie. Dlatego pierwsze statystyki trzeba czytać razem z informacjami o odwołaniach, obejściach i usługach pozostających poza zakresem.

---

W Stanach Zjednoczonych presja przenosi się z aplikacji do sali przesłuchań. Associated Press i TIME opisały dwudziestego dziewiątego grudnia zapowiedź lutowego posiedzenia komisji Izby Reprezentantów. Mają odpowiadać liderzy OpenAI, Anthropic, Google i Meta. Nie jest to jeszcze ustawa ani gotowa kontrola rynku, tylko publiczna próba rozliczenia firm z tego, jak wdrażają coraz mocniejsze modele.

Tłem są dobrowolne audyty bezpieczeństwa, ryzyko cyberataków wspieranych przez AI i wpływ automatyzacji na pracę. AP przypomina też, że niezależna grupa METR oceniła tempo rozwoju systemów Anthropic jako około dwa razy szybsze niż rok wcześniej. To wynik niezależnego raportu, a nie deklaracja firmy. Na przesłuchaniu ważniejsze od samych demonstracji będzie to, jakie firmy pokażą dane: liczbę incydentów, czas reakcji i zakres zewnętrznych testów.

Na razie nie znamy ostatecznej listy świadków, wszystkich pytań ani tego, czy posiedzenie przełoży się na projekt ustawy. Najbliższy termin to luty. Dla użytkowników liczyć się będzie nie sama obecność znanych nazwisk, lecz dokumenty i zobowiązania opublikowane po przesłuchaniu.

To także test wiarygodności dobrowolnych zasad. Firma może powiedzieć, że przeprowadza audyt, ale komisja może zapytać, kto go wykonał, jakie scenariusze obejmował i czy wyniki zostały ujawnione. Bez takich szczegółów przesłuchanie będzie wydarzeniem politycznym, a nie oceną bezpieczeństwa produktów.

---

Anthropic z kolei wyłączył test, który dotyczył samego komputera użytkownika. Firma poinformowała dwudziestego dziewiątego grudnia, że komponent nazwany Umber Finch miał wykrywać masowo tworzone konta i odsprzedaż dostępu do Claude Desktop. Test objął mniej niż dziesięć procent kont osobistych. Axios, po analizie kodu aplikacji, opisał możliwość sprawdzania między innymi ustawień bezpieczeństwa, identyfikatorów urządzenia i otwartych portów.

Anthropic twierdzi, że narzędzie nie czytało rozmów ani dokumentów. Jednocześnie firma przyznała, że kod był szerszy, niż wymagał cel testu, i zapowiedziała usunięcie zebranych informacji. Spór nie dotyczy więc tylko walki z oszustwami. Dotyczy też granicy między aplikacją odpowiadającą na pytania a programem, który może sprawdzać środowisko pracy bez wyraźnego komunikatu. Nie wiadomo, jaki był pełny zakres transmisji. Najbliższą zmianą ma być większa przejrzystość podobnych eksperymentów.

---

Na koniec produkt, który pokazuje inną stronę wyścigu. Alibaba udostępniła trzydziestego grudnia rodzinę Qwen-Audio-4: model do rozmowy w czasie rzeczywistym, model zamieniający tekst na mowę oraz model rozpoznający mowę. Według TechNode część post-treningu wykonano na układach Zhenwu firmy T-Head. Wersja syntezy ma obsługiwać sto trzydzieści osiem języków i dwadzieścia cztery dialekty, a rozmowa przez API zaczyna się od osiemnastu fenów za minutę.

Model czasu rzeczywistego ma słuchać i mówić bez czekania na pełny koniec wypowiedzi. Alibaba pokazuje też sterowanie zadaniami programistycznymi głosem: można je rozpocząć, zmienić albo anulować. To brzmi jak gotowy produkt, ale część liczb pochodzi z materiałów firmy i opisów branżowych. Ranking Artificial Analysis nie jest audytem całego systemu, a wynik w języku chińskim nie gwarantuje jakości po polsku.

Najbliższy sprawdzian jest praktyczny: dostępność API, opóźnienie odpowiedzi i jakość rozpoznawania w realnych rozmowach. Rzecz do zapamiętania z dzisiejszego odcinka jest prosta. Najważniejsze zmiany w AI dzieją się równocześnie w kodzie laboratoriów, na urządzeniach użytkowników, w regulacjach i w samych produktach. O ich wartości zdecydują nie obietnice, lecz kontrola dostępu, przejrzystość i wynik działania po wdrożeniu.

Dla polskiego odbiorcy oznacza to jeszcze jedno pytanie: czy nowy model będzie dostępny w europejskim regionie, jakie będą warunki wykorzystania głosu i jak dostawca poradzi sobie z prywatnością nagrań. Sama liczba języków na liście nie odpowiada na te pytania. Dopiero dokumentacja API i testy na rzeczywistych polskich wypowiedziach pokażą, czy premiera jest zmianą praktyczną, czy tylko kolejnym punktem w wyścigu modeli.
