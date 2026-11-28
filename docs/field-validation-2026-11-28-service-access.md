# Walidacja w terenie: kanał serwisowy podczas awarii sieci Windows — 2026-11-28

## Zakres

Rzeczywisty przypadek użycia PcDog1 jako niezależnego kanału dostępu
serwisowego do monitorowanego komputera Windows, który utracił dostęp do
internetu. Dokument opisuje wyłącznie wnioski istotne dla projektu PcDog.
Szczegóły środowiska (adresacja, nazwy hostów, konta, urządzenia sieciowe,
pełny raport incydentu i procedura rollback) są celowo przechowywane w
prywatnej dokumentacji wdrożenia, poza tym publicznym repozytorium.

## Wykryty problem (ogólnie)

Komputer Windows był połączony z Wi-Fi, ale nie miał internetu. Przyczyną był
konkurencyjny serwer DHCP na moście Wi-Fi–Ethernet w sieci lokalnej, który
przydzielał Windows siebie jako bramę i DNS, nie przekazując ruchu do
internetu. Główny router działał poprawnie. PcDog nie był przyczyną: kanał
USB nie dostarcza bramy ani DNS (zgodnie z
[USB Service Channel](usb-service-channel.md)), a analiza tras Windows
potwierdziła, że ani USB/RNDIS, ani ZeroTier nie przejmowały trasy domyślnej.

Obejście: tymczasowa statyczna konfiguracja IPv4 karty Wi-Fi Windows (brama i
DNS głównego routera). Usunięcie przyczyny w sieci lokalnej pozostaje zadaniem
otwartym w dokumentacji wdrożenia.

## Ścieżka dostępu

```text
Mac ──ZeroTier──▶ PcDog1 ──USB RNDIS 172.23.254.0/30 + SSH──▶ Windows (172.23.254.2)
```

Mac → PcDog1: `ssh <user>@<pcdog-zerotier-ip>` (zob.
[dostęp do PcDog1](raspberry-pi-access.md)). PcDog1 → Windows: dedykowany
klucz z [bootstrapu SSH Windows](windows-ssh-bootstrap.md) w `BatchMode`.

## Wynik: PASS — w granicach poniżej

### Potwierdzone

| Funkcjonalność | Dowód |
| --- | --- |
| Mac → PcDog1 przez ZeroTier i SSH | `ssh <user>@<pcdog-zerotier-ip> hostname` → `PcDog1` |
| PcDog1 → Windows przez USB/RNDIS i SSH | `usb0 172.23.254.1/30`, UDC `configured`, TCP/22 i logowanie kluczem do `172.23.254.2` |
| Diagnostyka Windows przy niedziałającym internecie Windows | Sesje PowerShell przez USB: adaptery, trasy, metryki, DHCP, DNS, proxy, zapora, dzienniki, testy TCP/HTTPS |
| Przywrócenie internetu na Windows | Zmiana adresu, bramy i DNS karty Wi-Fi przez SSH na kanale USB; po zmianie TCP do adresów zewnętrznych, DNS i HTTPS — OK w kilku powtórzeniach |
| Zachowanie kanału serwisowego podczas zmiany | Sesje SSH przez USB działały przed, w trakcie i po zmianie Wi-Fi |
| ZeroTier `ONLINE` na Windows po naprawie | `zerotier-one -q info` → `ONLINE`, sieć `OK` |
| Dostępność TCP/22 Windows przez ZeroTier po naprawie | Połączenie TCP z Maca i z PcDog1 na adres ZeroTier Windows, port 22 |
| Przygotowanie, uzbrojenie i anulowanie rollbacku | Jednorazowe zadanie Harmonogramu zadań Windows jako `SYSTEM`: zarejestrowane przed zmianą (stan `Ready`), anulowane po weryfikacji |

### Niepotwierdzone

| Element | Stan |
| --- | --- |
| Pełna sesja SSH Mac → Windows bezpośrednio przez ZeroTier | Nie testowano — sprawdzono wyłącznie połączenie TCP/22 |
| Rzeczywiste wykonanie automatycznego rollbacku | Nie wykonano — zadanie anulowano przed uruchomieniem |
| Stan klienta ZeroTier Windows przed naprawą | Nie odczytano; niedostępność przed naprawą jest wnioskiem z braku internetu |
| Rzeczywisty wydruk i skanowanie | Nie testowano — sprawdzono tylko dostępność portów urządzenia |
| `scripts/windows-network-recovery.py` podczas incydentu | Nie uruchamiano |

### Granice wyniku

- Wynik dotyczy wyłącznie ścieżki ZeroTier → PcDog1 → USB/RNDIS → SSH i
  wykonanych przez nią operacji administracyjnych. **Nie** obejmuje GPIO,
  POWER, RESET, monitorowania LED, Web UI, `pcdog` CLI ani
  `scripts/windows-network-recovery.py`.
- Diagnostykę, zmianę konfiguracji Windows i rollback przygotował ręcznie agent
  Codex poleceniami PowerShell przez SSH. **Rollback przez zadanie `SYSTEM`
  na Windows jest procedurą administracyjną, nie funkcją runtime PcDog.**

## Obserwacje przydatne dla projektu

- Domyślną powłoką OpenSSH na tym Windows był `cmd`. Polecenia PowerShell
  nieinteraktywnie: `ssh -o RemoteCommand=none -o RequestTTY=no <host>
  "powershell.exe -NoProfile -NonInteractive -Command -" < skrypt.ps1`.
  W trybie `-Command -` (stdin) wieloliniowe bloki `foreach`/`if` były cicho
  pomijane — instrukcje z blokami trzeba pisać w jednej linii albo przesłać
  plik i uruchomić `-File`.
- ICMP do Windows przez USB był blokowany przez zaporę Windows; dostępność
  należy oceniać po TCP/22.
- WNIOSEK: Recovery Level 1 z
  [Windows network recovery](windows-network-recovery.md)
  (`Restart-NetAdapter`) nie usunąłby tej awarii — po restarcie adaptera
  Windows ponownie mógłby otrzymać błędną bramę od konkurencyjnego DHCP.
  Klasyfikacja diagnostyczna narzędzia (brama osiągalna, brak internetu)
  pozostaje jednak użyteczna. Nie weryfikowano tego uruchomieniem narzędzia.
