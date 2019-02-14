# Moje spojrzenie na udane _code review_


### _Code review_ - czym jest?
Proces techniczno - społeczny(!?), będacy formą statycznej analizy kodu, mający 
na celu wykrycie błędów, tzw. "smrodków w kodzie" (ang. _code smells_), rozbieżności
z przyjętym stylem, a także okazją do ewaluacji poziomu kodowania i dania
 informacji zwrotnej.
 
 ### _Code review_ - czym nie jest?
 Okazją do udowodnienia, że:
 * Ja wiem wszystko - "_Zobacz jaki jestem zajedwabisty!_"
 * Ty nie wiesz nic - "_To co napisałeś jest tak słabe, że jak patrzę to dostaję,
 migotania przedsionków_"
 
 ## Czynności wstępne
 
 ### Konwencje 
 * Czy w danym języku są przyjęte jakieś standardy/konwencje/zalecenia odnośnie stylu/
  sposobu pisania kodu (jak pisać nazwy zmiennych, klas, itp; indentacji; strukturyzowania plików źródłowych;
 itd.)? 
 _Przykłady_: [PEP8](https://www.python.org/dev/peps/pep-0008/), 
 [Zen of Python](https://artifex.org/~hblanks/talks/2011/pep20_by_example.pdf)
 * Czy zespół posiada własny kodeks (_coding style_)? 
 _Przykłady_: [Python Coding
 Style by Concent Team](https://github.com/Code-Poets/coding-style/wiki/python-style)
 
 
 ### Znajomość problemu
 Żeby *dobrze* zreview-ować kod, muszę wiedzieć jaki problem stara się on rozwiązać.
 Jeśli jest podlinkowane issue / dokumentacja / blueprint - staram się z nią zapoznać
  i zrozumieć. Ciężko ocenić czy logika biznesowa jest zaimplementowana poprawnie
  jeśli jej nie znam / nie rozumiem ;)
  
  
 ### Automaty
 Czas programisty bywa dość drogi, więc jeżeli da się zautomatyzować jego pracę -
 należy to zrobić. Dlatego warto korzystać z narzędzi do statycznej analizy kodu
 (ang [_linters_](https://en.wikipedia.org/wiki/Lint_(software))). Dzięki temu,
 jako reviewujący mogę skupić się bardziej na logice biznesowej, a mniej na "spacjach".
 
 ## Review
 
 ### Przykłady
 Jeden obraz wart jest tysiąca słów. Kilka linijek kodu, może lepiej wytłumaczyć
 moje sugestie niż wielozdaniowa rozprawka.
 _Przykłady_: [1](https://github.com/golemfactory/concent/pull/1015#discussion_r241317673)
 [2](https://github.com/golemfactory/concent/pull/1097#discussion_r252695523)
 
 
 ### Zaufanie
 Nawet jeśli mam uwagi do kodu, nie zawsze używam opcji `request changes`. Robię
 to tylko wtedy, gdy z całą pewnością wiem, że będę chciał ponownie obejrzeć kod 
 po poprawkach. Jeśli zmiany są niewielkie albo jestem pewny, że osoba, która ma
 je zrobić poradzi sobie z tym bez "nadzorcy", klikam `approve changes`.
 
 _Przykłady_: [1](https://github.com/golemfactory/concent/pull/1015#pullrequestreview-184557408)
 [2](https://github.com/golemfactory/concent/pull/1097#pullrequestreview-198622531)
 
 
 ### Oszczędzać czas - swój i innych
 Staram się robić review sprawnie i najszybciej jak się da. Ograniczam liczbę "rund"
 do minimum. Ich duża ilość nie tylko zajmuje dużo czasu, ale również nie poprawia morale
 (zarówno autora PR-a jak i review-era).
 
 ### Docenić dobre rozwiązania
 Review jest bardzo dobrą okazją do dania komuś feedback-u. Komentarze do kodu nie muszą
 zawierać jedynie uwag krytycznych - jeśli widzę fajne/sprytne rozwiązanie staram się
 zostawić chociaż "łapkę w górze" ;) 
 
 _Przykłady_: [1](https://github.com/golemfactory/concent/pull/1043#discussion_r243517289)
 
 ### Zostawić możliwość decyzji
 Nie wszystko w programowaniu jest czarno-białe. Staram się nie pozwolić, żeby 
 moje osobiste preferencje (w sprawach niedogmatycznych) stawały się "prawdą objawioną".
 Zostawianie możliwości wyboru podnosi morale ;)
 
 _Przykłady_: [1](https://github.com/golemfactory/concent/pull/1097#discussion_r252695523)
 
 
 ### Reviewować zmiany
 Czasami widzę, że jest jakiś błąd/coś do poprawienia w kodzie, który leży *obok* 
 kodu, który został zmodyfikowany. Uważam za nietakt *wymagać*, żeby autor PR-a 
 musiał to zmienić. Jeśli zmiany są małe - proszę/pytam czy może to zrobić w ramach
 tego PR-a. Jeśli nie - robię (albo proszę o zrobienie) osobne _issue_.
 
 
 ### Forma grzecznościowa
 Słowa mają znaczenie. Staram się, żeby moje uwagi nie miały formy "oskarżającej".
 Preferuję zwroty typu "_could we have it..._", "_please move it to..._",
 "_rasie -> **raise**_", "_please extract it to..._", "_I would suggest..._"
 
 _Przykłady_: [1](https://github.com/golemfactory/concent/pull/1015#discussion_r241330751)
 [2](https://mtlynch.io/human-code-reviews-1/#never-say-you)
 
 
### Do domu
Gorąco zachęcam do przeczytania serii artykułów o robieniu review jak człowiek ;)
[Part One](https://mtlynch.io/human-code-reviews-1/)
[Part Two](https://mtlynch.io/human-code-reviews-2/)
 
### Video
[https://drive.google.com/drive/u/0/folders/1CrgTN09Q0uEKqls-IuO7_kWvF6bzc2Pa](https://drive.google.com/drive/u/0/folders/1CrgTN09Q0uEKqls-IuO7_kWvF6bzc2Pa)