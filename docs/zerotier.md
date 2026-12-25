# ZeroTier w PcDog

ZeroTier jest opcjonalnym, dodatkowym kanałem zdalnej łączności PcDog. Bootstrap instaluje go oficjalnym instalatorem `https://install.zerotier.com`, włącza i uruchamia `zerotier-one.service`. Nie zmienia Wi-Fi, USB, RNDIS, ECM, DHCP, adresacji `172.23.254.0/30`, tras domyślnych, NAT, bridge ani managed routes. PcDog nie konfiguruje exit node ani routingu między interfejsami.

## Network ID

Network ID nie jest przechowywany w repozytorium. Podaj go jednorazowo jako konfigurację deploymentu (preferowane) albo zapisz lokalnie, z prawami tylko dla roota:

```bash
sudo install --directory --owner=root --group=root --mode=755 /etc/pcdog
sudo sh -c 'umask 077; printf "%s\\n" "PCDOG_ZEROTIER_NETWORK_ID=<16-znakowy-hex-network-id>" > /etc/pcdog/zerotier.conf'
sudo ./scripts/bootstrap.sh
```

Alternatywnie dla pojedynczego przebiegu: `sudo PCDOG_ZEROTIER_NETWORK_ID=<id> ./scripts/bootstrap.sh`. Nie dodawaj tego pliku ani ID do Gita. Brak Network ID nie blokuje instalacji: bootstrap komunikuje, że join został celowo pominięty.

## Pierwsze dołączenie i autoryzacja

Gdy ID jest skonfigurowane, bootstrap wykonuje `zerotier-cli join` tylko wtedy, gdy urządzenie nie jest jeszcze członkiem wskazanej sieci. `ACCESS_DENIED` oznacza zwykle poprawne dołączenie oczekujące na ręczną autoryzację: zatwierdź node w panelu ZeroTier Central. Bootstrap nie robi automatycznej autoryzacji API ani pętli retry. Błąd polecenia `join` lub nieprawidłowy ID kończy bootstrap błędem.

Kolejne uruchomienie nie reinstaluje ZeroTier, nie wykonuje zbędnego join i nie restartuje aktywnej usługi.

## Diagnostyka i nieużywanie

Pełny, wyłącznie odczytowy raport (wersja, systemd, Node ID, CLI, członkostwo i adresy) daje:

```bash
./scripts/zerotier-status.sh
```

Network ID jest celowo ukryty w raporcie, ponieważ PcDog traktuje go jako konfigurację deploymentu. Można też użyć `systemctl is-enabled zerotier-one`, `systemctl is-active zerotier-one`, `zerotier-cli status` oraz `zerotier-cli listnetworks`.

Aby nie używać ZeroTier, nie twórz `zerotier.conf`; usługa pozostanie dostępna, ale PcDog nie wykona join. Wyłączenie usługi jest świadomą decyzją operatora: `sudo systemctl disable --now zerotier-one`.


## Bieżące urządzenie w ZeroTier Central

Stan potwierdzony 2026-12-25: urządzenie PcDog1 ma w ZeroTier Central nazwę wyświetlaną **PcDog SOTAX**. Jest autoryzowanym członkiem prywatnej sieci LAB; lokalne `zerotier-cli listnetworks` zwróciło dla niej status `OK`. Nazwa **PcDog SOTAX** jest etykietą urządzenia w ZeroTier Central i nie oznacza zmiany systemowego hostname. Szczegóły identyfikacyjne sieci i adresację pozostawia się poza repozytorium.


## Alias SSH na macOS

Stan potwierdzony 2026-12-25 po migracji PcDog do LAB:

- Alias w `~/.ssh/config`: `pcdog`.
- `HostName 10.125.71.205` (adres PcDog SOTAX w LAB).
- `User krzysztof`.
- Klucz: `~/.ssh/id_ed25519`.
- `IdentitiesOnly yes`.

Łączenie z Maca: `ssh pcdog`.

Weryfikacja rzeczywista: logowanie zakończone sukcesem; `SSH_CONNECTION` zwróciło źródło `10.125.71.117` i cel `10.125.71.205:22`. Na PcDog `zerotier-cli listnetworks` pokazało wyłącznie sieć LAB ze statusem `OK`. Alias zastępuje wcześniejszy adres `10.71.23.50` ze starej sieci `sotax_old`.

Zmiana dotyczy lokalnego pliku SSH na Macu; dokumentacja opisuje konfigurację, ale nie zawiera prywatnego klucza ani kopii pliku konfiguracyjnego.


## Sieć SOTAX-SECURE — migracja adresacji Maca (stan 2026-12-25)

Zrzuty ZeroTier Central z 2026-12-25 dokumentują sieć **SOTAX-SECURE** w organizacji **SOTAX** (Infrastructure → SOTAX-SECURE). Jest to sieć przeznaczona dla komputerów związanych z rozwojem aplikacji KSeF. Nie należy utożsamiać jej z siecią LAB używaną przez PcDog ani ze starą siecią `sotax_old`.

### Konfiguracja sieci

- IPv4 subnet: `10.71.23.0/24`.
- Automatyczny zakres przydziału nowych adresów: `10.71.23.150–10.71.23.199`.
- Automatyczne przydzielanie IPv4 jest włączone.
- Network ID i publiczny adres IP/port celowo pominięto w repozytorium.

### Mac — stan po uporządkowaniu adresów

- Device ID: `d84ed57137`.
- Nazwa w ZeroTier Central: **Mac**.
- Status: **Authorized**.
- Docelowy adres ZeroTier: `10.71.23.10`.
- Wersja klienta: `v1.16.0`, macOS.
- Ostatni zrzut pokazuje **jeden adres**: `10.71.23.10`.
- Dodatkowy adres tymczasowy `10.71.23.160`, wcześniej przypisany równolegle w tej sieci podczas przejścia, został usunięty.
- Liczba urządzeń w sieci: **1**; liczba autoryzowanych: **1**.

Adres `10.71.23.10` został przeniesiony z puli dynamicznej do ręcznego przypisania urządzeniu Mac. Zakres automatyczny `.150–.199` pozostaje odrębny, więc nie obejmuje adresu statycznego `.10`.

### Ważne — przejście nie jest jeszcze zakończone

Na dzień 2026-12-25 aktywne prace w VS Code nadal korzystają ze starej sieci `sotax_old`. Nie odłączać Maca ani pozostałych używanych urządzeń od `sotax_old` i nie usuwać starej sieci, dopóki te prace nie zostaną zakończone i łączność w SOTAX-SECURE nie zostanie osobno sprawdzona. Obecny wpis opisuje stan konfiguracji i adresacji, a nie zakończoną migrację wszystkich hostów.

Na panelu widoczny był baner informujący o incydencie bezpieczeństwa z 21 grudnia 2026 r.; odnotowuje się go wyłącznie jako stan interfejsu w chwili wykonania zrzutu, bez wnioskowania o wpływie na sieć.
