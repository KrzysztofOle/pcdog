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


## Dodatkowa sieć SOTAX-SECURE — stan Maca

Zrzut ekranu z ZeroTier Central z 2026-12-25 dokumentuje osobną sieć **SOTAX-SECURE** w organizacji SOTAX (ścieżka: Infrastructure → SOTAX-SECURE → Member Devices). Nie należy utożsamiać jej z siecią LAB używaną przez PcDog.

Stan widoczny na zrzucie:
- Liczba urządzeń: **1**; liczba autoryzowanych urządzeń: **1**.
- Jedyny członek: nazwa **Mac**, Device ID `d84ed57137`.
- Status: **Authorized**.
- Adres ZeroTier: `10.195.225.10`.
- Wersja klienta: `v1.16.0`, platforma macOS.
- Ostatnia aktywność: „a few seconds ago” w chwili wykonania zrzutu.
- Panel nie pokazywał odrzuconych urządzeń (przełącznik „Show 0 Rejected Devices”).

Na górze panelu widoczny był baner informujący o incydencie bezpieczeństwa z 21 grudnia 2026 r. Jest to obserwacja interfejsu w chwili wykonania zrzutu, a nie samodzielna diagnoza wpływu incydentu na tę sieć.

**Granice dokumentacji:** Network ID oraz publiczny adres IP/port widoczne na zrzucie celowo nie są kopiowane do repozytorium. Zrzut potwierdza członkostwo i autoryzację urządzenia Mac w SOTAX-SECURE; nie potwierdza łączności SSH ani członkostwa Maca w sieci LAB.
