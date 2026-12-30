Google przyznaje, że w czasie świąt napastnik skopiował kod dwóch modeli Gemini. Anthropic wyłącza ukryty test sprawdzający komputery użytkowników Claude. A Google ogranicza odpowiedzi dotyczące łamania kryptografii. To trzy różne zdarzenia, ale łączy je jedno pytanie: jak dużo dostępu i kontroli mogą mieć systemy AI, zanim użytkownik, klient albo regulator powie „stop”. Jest trzydziesty grudnia dwa tysiące dwudziestego szóstego roku.

---

Najważniejsza wiadomość dotyczy Google i kradzieży kodu modeli Gemini. Według Associated Press, firma ujawniła dwudziestego dziewiątego grudnia, że w dniach dwudziestego czwartego i dwudziestego piątego grudnia napastnik włamał się do chmurowego środowiska testowego. Wykorzystał podatność związaną z poświadczeniem pracownika i skopiował kod dwóch modeli: Gemini 4 Hydrogen oraz Gemini 4 Carbon.

To nie jest informacja o wycieku rozmów użytkowników. Google twierdzi, że nie znalazł śladów dostępu do danych klientów ani do modeli, które nie zostały jeszcze opublikowane. Skradziono kopie kodu modeli dostępnych publicznie. To jednak nadal poważny sygnał, bo kod modelu pokazuje elementy konstrukcji systemu, a środowisko testowe miało być miejscem, w którym takie zasoby są odseparowane od zwykłej działalności.

Reuters, w relacji dostępnej przez Yahoo, potwierdził te dwa modele i fakt, że incydent dotyczył świątecznego okresu. Nie znamy pełnego zakresu dostępu, nie wiemy też, jak długo napastnik pozostawał w środowisku i dlaczego Google poinformował o sprawie dopiero kilka dni później. Najbliższym sprawdzianem będzie wyjaśnienie, czy firma zmieni sposób zarządzania poświadczeniami i izolowania kodu modeli. Dla całej branży lekcja jest prosta: ochrona modelu nie kończy się na samych wagach. Obejmuje także kod, narzędzia testowe i konta ludzi, którzy mają do nich dostęp.

---

Drugi temat dotyczy Anthropic i programu Claude Desktop. Firma opublikowała wyjaśnienie po ujawnieniu, że aplikacja miała moduł nazwany Umber Finch. Był to test antyfraudowy: miał pomagać wykrywać masowo tworzone konta i odsprzedawanie dostępu do Claude. Anthropic twierdzi, że test działał od piętnastego do dwudziestego siódmego grudnia i objął mniej niż dziesięć procent osobistych kont Free, Pro, Max i Ultra.

Według oficjalnego wyjaśnienia aplikacja sprawdzała między innymi wersję systemu, identyfikatory urządzenia, ustawienia szyfrowania dysku, ochronę antywirusową i część ustawień bezpieczeństwa. Firma zapewnia, że nie czytała rozmów ani dokumentów. Jednocześnie przyznała, że kod był szerszy, niż wymagał cel testu, i że mógł umożliwić dostęp do danych, których ostatecznie nie zebrano. Test wyłączono, a Anthropic deklaruje usuwanie zebranych informacji.

Axios opisał reakcję użytkowników i programistów, którzy uznali, że tak szeroka kontrola urządzenia bez jasnego komunikatu podważa zaufanie. Spór nie dotyczy wyłącznie tego, czy firma walczyła z oszustwami. Dotyczy granicy między aplikacją, która odpowiada na pytania, a uprzywilejowanym programem mogącym sprawdzać komputer. Na razie nie wiadomo, które konta zostały objęte testem ani pełny zakres danych faktycznie wysłanych do Anthropic. Firma zapowiada większą przejrzystość przy podobnych eksperymentach.

---

Trzecia zmiana jest mniej widoczna, ale może stać się ważnym precedensem. Google DeepMind rozpoczął wdrażanie zabezpieczeń w najnowszych modelach Gemini, obecnie Carbon i Neon. Mają one ograniczać użycie modelu do osłabiania szeroko stosowanych systemów kryptograficznych. Kryptografia to matematyczne zabezpieczenia, które chronią między innymi połączenia internetowe, bankowość i podpisy cyfrowe.

Google zmienił też politykę użycia generatywnej AI. Wprost zakazuje próśb, których celem byłoby łamanie popularnych schematów kryptograficznych albo zmniejszanie ich bezpieczeństwa. Jednocześnie firma zaznacza, że Gemini nadal może pomagać w obronie systemów, przeglądach kodu, edukacji i nauce kryptografii. Tom's Guide wskazuje praktyczny skutek: część promptów może teraz kończyć się odmową.

Ważne jest to, czego Google nie ogłosił. Nie ma informacji, że Gemini złamał konkretny szyfr albo że doszło do realnego ataku. To decyzja prewencyjna, podjęta po rozmowach z obrońcami i rządem Stanów Zjednoczonych. Napięcie polega na tym, że ta sama wiedza może pomóc administratorowi naprawić system i napastnikowi szukać słabości. Kolejny test będzie praktyczny: czy zabezpieczenia odróżnią badacza i obrońcę od osoby, która chce obniżyć bezpieczeństwo infrastruktury.

---

Na koniec polityka. TIME podał dwudziestego dziewiątego grudnia, że dziewiątego lutego przed komisją Izby Reprezentantów mają wystąpić Elon Musk, Sam Altman, Dario Amodei, Sundar Pichai i Mark Zuckerberg. To szefowie firm rozwijających najważniejsze platformy AI. Wspólne przesłuchanie ma rozpocząć szerszą kontrolę nad rozwojem technologii po zmianie układu sił w Kongresie.

Associated Press przypomina, że Altman już wcześniej wzywał do silniejszego federalnego nadzoru, argumentując, że modele przewyższają ludzi w niektórych zadaniach, a metody mierzenia ich bezpieczeństwa pozostają niedoskonałe. To tworzy paradoks: liderzy branży proszą o reguły, ale każda reguła może podnieść koszty, spowolnić wdrożenia albo zmienić przewagę konkurencyjną.

Na razie znamy datę i listę zaproszonych, nie znamy natomiast ostatecznego zakresu pytań ani tego, czy przesłuchanie doprowadzi do ustawy. Dziewiątego lutego kluczowe będą trzy kwestie: odpowiedzialność za szkody powodowane przez agentów, dostęp do danych i komputerów użytkowników oraz bezpieczeństwo modeli zdolnych pomagać w cyberatakach. Dzisiejsza rzecz do zapamiętania jest krótka: rok kończy się nie wyścigiem samych możliwości, ale walką o granice dostępu. To one zdecydują, czy AI będzie narzędziem, któremu można zaufać.

W przesłuchaniu istotne będzie również to, czy politycy potraktują te sprawy jako jeden problem. Kradzież kodu dotyczy ochrony laboratoriów. Test Claude dotyczy prywatności i uprawnień aplikacji. Zabezpieczenia kryptograficzne dotyczą ryzyka nadużycia wiedzy. Wspólna jest jednak odpowiedzialność za systemy, które działają na dużą skalę i coraz częściej mają dostęp do narzędzi poza samym oknem rozmowy.

Jeżeli komisja ograniczy się do pytań o tempo rozwoju modeli, debata będzie niepełna. Najbardziej praktyczne pytania brzmią: kto zatwierdza eksperymenty na użytkownikach, kto może wejść do środowiska testowego, jakie logi pozostają po incydencie i jak użytkownik może odwołać się od decyzji systemu. Odpowiedzi na te pytania przełożą się na codzienne korzystanie z AI bardziej niż same deklaracje o następnym przełomie.

Warto rozdzielić trzy poziomy incydentu Google. Pierwszy to bezpieczeństwo operacyjne: czy konto pracownika miało zbyt szerokie uprawnienia. Drugi to ochrona własności intelektualnej: kod może ujawnić architekturę i słabe punkty procesu. Trzeci to komunikacja. Google mówi o braku dostępu do danych klientów, ale nie podał wszystkich technicznych szczegółów. Nie należy więc opisywać tego jako katastrofy dla użytkowników, ale też nie jako zdarzenia bez konsekwencji.

Dla firm lekcja z Claude Desktop jest równie praktyczna. Aplikacja może mieć dostęp do informacji o systemie, sieci i zabezpieczeniach. Sama obecność takiego mechanizmu nie dowodzi kradzieży danych, ale dział IT powinien wiedzieć, jakie komponenty są instalowane, kiedy aktualizują się automatycznie i jakie połączenia wychodzą z urządzenia.

W przypadku kryptografii liczyć się będzie nie tylko liczba zablokowanych odpowiedzi, ale też jakość bezpiecznych odpowiedzi zastępczych. Obrońca powinien otrzymać pomoc w wykryciu błędu, migracji do bezpieczniejszego algorytmu albo testach odporności. To granica między moderacją a kontrolą możliwości modelu. Oba mechanizmy muszą działać razem, bo intencję użytkownika trudno ocenić na podstawie jednego zdania.
