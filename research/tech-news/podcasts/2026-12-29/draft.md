# Szkic odcinka, 29 grudnia 2026

## Układ
1. Google i kod Gemini 4: temat główny. Oś: co znaczy słowo „kod”, wagi a oprogramowanie.
2. Oszuści z cyfrowymi twarzami: praktyczna obrona.
3. Umber Finch w Claude Desktop: stanowisko firmy i krytyka obok siebie.
4. Radary pasywne: jak działają i czego nie wiemy.

## Zasady przyjęte w tym odcinku
- Tylko fakty z ostatnich 24 godzin; każdy temat ma co najmniej dwa otwarte źródła z różnych domen.
- Tesla i NHTSA odłożone: decyzję podjęto w poniedziałek, a jej godzina jest nieznana.

Ktoś wszedł w Wigilię do testowego środowiska Google i wyniósł kod dwóch modeli sztucznej inteligencji Gemini. Firma przyznała to publicznie dzisiaj. Nie powiedziała jednak rzeczy najważniejszej: co dokładnie kryje się pod słowem „kod”.

Tu Pavbot Tech Podcast, wtorek, dwudziesty dziewiąty grudnia. Będzie też o oszustach, którzy zakładali cyfrowe twarze bankowców, o programie Anthropic zaglądającym do ustawień komputerów i o radarach, które tylko słuchają.

Najpierw Google. Włamanie trwało dwudziestego czwartego i dwudziestego piątego grudnia. Napastnik wykorzystał lukę związaną z danymi logowania pracownika i dostał się do osobnego środowiska testowego w chmurze. Skopiował stamtąd kod dwóch modeli: Gemini cztery Hydrogen i Gemini cztery Carbon. Oba są już powszechnie dostępne, więc nie chodzi o tajną premierę.

Spółka podała też, czego nie znalazła. Nie widzi śladów manipulowania modelami ani pomocy kogoś z wewnątrz. Nic nie wskazuje na dostęp do danych klientów, danych treningowych czy modeli, które dopiero powstają. Właściciel Google, koncern Alphabet, zgłosił sprawę amerykańskiemu nadzorowi giełdowemu, a do śledztwa włączono organy ścigania.

Teraz to kluczowe słowo. Model językowy składa się, w uproszczeniu, z dwóch części. Pierwsza to program, który przyjmuje pytanie, uruchamia obliczenia i oddaje odpowiedź. Druga to wagi, czyli ogromny zbiór liczb ustalonych podczas treningu. To w nich zapisane jest wszystko, czego model się nauczył.

Różnica przypomina kradzież planu kuchni i kradzież wszystkich receptur razem z doświadczeniem kucharza. Juan Andrés Guerrero-Saade z firmy SentinelOne tłumaczy, że wyciek samego oprogramowania nie byłby aż tak niepokojący. Gdyby jednak wyniesiono wagi, złodziej mógłby prawdopodobnie odtworzyć część oferty Google, nie płacąc za trening. Mógłby też uruchomić taką kopię u siebie, poza zasięgiem blokad producenta.

Google tego nie rozstrzygnęło. Nie podało również, ile danych zniknęło ani na czym polegała luka. Dodało za to, że próby kopiowania modeli powtarzają się od dawna, także u konkurentów. Część napastników w ogóle się nie włamuje. Masowo zadaje modelowi pytania i na jego odpowiedziach uczy własny, tańszy system. Branża nazywa to destylacją. Dopóki firma nie wyjaśni szczegółów, nie da się uczciwie nazwać tego ani katastrofą, ani drobnym incydentem.

Dla zwykłego użytkownika Gemini wniosek jest spokojniejszy. Nie ma informacji o przejętych kontach, więc ta sprawa nie wymaga zmiany hasła. Lekcja dotyczy raczej firm. Drzwi otworzyły dane jednego pracownika, i to w środowisku testowym, które łatwo potraktować ulgowo, bo przecież nie obsługuje klientów.

Od kradzieży kodu do kradzieży oszczędności. Ukraińska Prokuratura Generalna poinformowała dzisiaj o rozbiciu grupy, która okradała klientów polskich banków. Sprawcy dzwonili do osób z baz danych, mówili o podejrzanej transakcji i namawiali do przelania pieniędzy w rzekomo bezpieczne miejsce. Trafiały one na konta podstawionych osób i do portfeli kryptowalutowych.

Do głosu dochodził obraz. Podczas rozmowy wideo oszuści nakładali cyfrowe maski, żeby wyglądać jak pracownicy banku. Do tego biegle mówili po polsku. Dwa odruchy, które dotąd pomagały rozpoznać oszustwo, czyli obcy akcent i niechęć do pokazania twarzy, w tym przypadku zawodziły.

Dwudziestego pierwszego grudnia śledczy przeprowadzili osiem przeszukań. Zabezpieczyli komputery, telefony, gotówkę i gotowe scenariusze rozmów. Zarzuty usłyszały cztery osoby. Domniemany organizator trafił do aresztu, z którego może wyjść za kaucją miliona hrywien, czyli około dziewięćdziesięciu dwóch tysięcy złotych. W opisanym przez media komunikacie nie ma liczby poszkodowanych Polaków. To nie pierwsza taka sprawa. W listopadzie ukraińskie służby antykorupcyjne ujawniły grupę podejrzewaną o opłacanie wysokich funkcjonariuszy w zamian za ochronę podobnych centrów telefonicznych.

Obrona pozostaje prosta i nie wymaga rozpoznawania fałszywej twarzy. Rozłącz się i sam zadzwoń do banku, wybierając numer z karty. Nie oddzwaniaj na numer, który podał rozmówca, i nie zostawaj na linii, nawet jeśli straszy, że za chwilę znikną wszystkie pieniądze. Pośpiech jest częścią tego scenariusza. Prośba o przelanie oszczędności na konto techniczne lub bezpieczne to sygnał, żeby zakończyć rozmowę.

Trzeci temat dotyczy zaufania do programów, które sami instalujemy. Anthropic, twórca asystenta Claude, potwierdził usunięcie z aplikacji na komputery ukrytego modułu o nazwie Umber Finch. Serwis The Verge opisał dzisiaj, że funkcja po cichu zbierała informacje o urządzeniach części klientów. Chiński programista, który ją wykrył, naliczył w raporcie sto trzydzieści sześć pól z danymi.

Według firmy był to test wymierzony w masowe zakładanie i odsprzedawanie fałszywych kont. Trwał od piętnastego do dwudziestego siódmego grudnia i objął mniej niż dziesięć procent kont prywatnych. Zbierano między innymi identyfikatory sprzętu zamienione w ciąg znaków, informacje o antywirusie i korzystaniu z sieci VPN. Anthropic zapewnia, że nie czytał rozmów ani dokumentów, i zapowiada skasowanie zebranych danych.

Krytycy mówią wprost o oprogramowaniu szpiegującym. Sama spółka przyznaje, że kod sięgał szerzej, niż wymagał test, i mógł dawać dostęp do danych, których nie pobrała. Użytkownicy nie dostali wcześniej wyraźnej informacji. Walka z nadużyciami jest zrozumiała, ale o takim sprawdzaniu powinniśmy dowiadywać się od producenta, a nie od osoby, która rozebrała program na części. Kto używa tej aplikacji, powinien ją zaktualizować, bo nowa wersja usuwa nieaktywny już kod.

I na koniec technika, która działa dzięki milczeniu. Agencja Uzbrojenia podpisała dzisiaj umowę na radary pasywne dla wschodniej granicy. Dostarczy je polska spółka XY-Sensing za osiemdziesiąt dziewięć milionów złotych.

Zwykły radar wysyła impuls i czeka na echo. Przy okazji zdradza, gdzie stoi. Radar pasywny niczego nie nadaje. Wykorzystuje fale, które i tak są w powietrzu: radio FM, radio cyfrowe i telewizję naziemną. Kiedy taki sygnał odbije się od samolotu albo drona, urządzenie wychwytuje zmianę i na jej podstawie wylicza ruch obiektu. Stacja muzyczna staje się więc, zupełnie bez swojej wiedzy, częścią systemu obserwacji nieba.

Jest też haczyk. Skoro radar korzysta z cudzych nadajników, zależy od tego, czy one działają. Dlatego wojsko mówi o dodatkowej linii dozoru, a nie o zastąpieniu obecnych stacji. Na sprzęt trzeba będzie poczekać do pierwszego kwartału dwa tysiące dwudziestego ósmego roku, a liczby zestawów nie ujawniono. Serwis Defence dwadzieścia cztery zwraca uwagę, że producent ma w ofercie dwie pasujące wersje: stacjonarną w kontenerze i mobilną na pojeździe. Według danych firmy zasięg sięga trzystu kilometrów. Która wersja trafi na granicę, na razie nie wiadomo.

Z dzisiejszych historii najszybciej przyda się ta o bankach. Jeśli w Nowy Rok zadzwoni do kogoś z waszych bliskich bardzo przekonujący bankowiec z kamerą, niech wiedzą, że twarz na ekranie niczego już nie dowodzi. To był Pavbot Tech Podcast. Do usłyszenia.
