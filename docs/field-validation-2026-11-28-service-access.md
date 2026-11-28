# Walidacja w terenie: kanał serwisowy podczas awarii sieci Windows — 2026-11-28

## Zakres

Rzeczywisty przypadek użycia PcDog1 jako niezależnego kanału dostępu
serwisowego do monitorowanego komputera Windows, który utracił dostęp do
internetu. Szczegóły środowiska (adresacja LAN, nazwy hostów, urządzenia,
pełny raport incydentu, rollback) są celowo przechowywane w prywatnym
repozytorium dokumentacji wdrożenia:
<https://github.com/KrzysztofOle/sotax>
(`docs/incidents/2026-11-28-internet-outage-rogue-dhcp.md`).

## Wykryty problem (ogólnie)

Komputer Windows był połączony z Wi-Fi, ale nie miał internetu. Przyczyną był
konkurencyjny serwer DHCP na moście Wi-Fi–Ethernet w sieci lokalnej, który
przydzielał Windows siebie jako bramę i DNS, nie przekazując ruchu do
internetu. Główny router działał poprawnie. PcDog nie był przyczyną: kanał
USB nie dostarcza bramy ani DNS (zgodnie z
[USB Service Channel](usb-service-channel.md)), a analiza tras Windows
potwierdziła, że ani USB/RNDIS, ani ZeroTier nie przejmowały trasy domyślnej.

Obejście: tymczasowa statyczna konfiguracja IPv4 karty Wi-Fi Windows (brama i
DNS głównego routera). Przyczyna w sieci lokalnej pozostaje do usunięcia w
ramach dokumentacji wdrożenia.

## Ścieżka dostępu

```text
Mac ──ZeroTier──▶ PcDog1 (10.71.23.50) ──USB RNDIS 172.23.254.0/30 + SSH──▶ Windows (172.23.254.2)
```

PcDog1 → Windows używa dedykowanego klucza z
[bootstrapu SSH Windows](windows-ssh-bootstrap.md) w `BatchMode`.

## Potwierdzone funkcjonalności — wynik: PASS

| Funkcjonalność | Dowód |
| --- | --- |
| Mac → PcDog1 przez ZeroTier | `ssh krzysztof@10.71.23.50 hostname` → `PcDog1` |
| PcDog1 → Windows przez USB/RNDIS i SSH | `usb0 172.23.254.1/30`, UDC `configured`, TCP/22 i logowanie kluczem do `172.23.254.2` |
| Dostęp do Windows mimo braku internetu na Windows | Sesje PowerShell przez USB przy niedziałającym internecie Windows |
| Zdalna diagnostyka sieci Windows | Adaptery, trasy, metryki, DHCP, DNS, proxy, zapora, dzienniki, testy TCP/HTTPS |
| Zdalna zmiana konfiguracji Wi-Fi Windows | Adres, brama i DNS ustawione przez SSH na kanale USB |
| Zachowanie kanału USB podczas naprawy | Sesje SSH przez USB działały przed, w trakcie i po zmianie Wi-Fi |
| Odzyskanie dostępu przez ZeroTier na Windows | Po naprawie klient ZeroTier Windows `ONLINE`; Mac → Windows po ZeroTier TCP/22 OK |
| Kontrolowany rollback niezależny od sesji SSH | Jednorazowe zadanie Harmonogramu zadań Windows jako `SYSTEM`, uzbrojone przed zmianą i anulowane po weryfikacji |

## Granice wyniku

- Wynik dotyczy wyłącznie ścieżki ZeroTier → PcDog1 → USB/RNDIS → SSH i
  wykonanych przez nią operacji administracyjnych. **Nie** obejmuje GPIO,
  POWER, RESET, monitorowania LED, Web UI, `pcdog` CLI ani
  `scripts/windows-network-recovery.py` (nieużywane w tym przypadku).
- Diagnostykę, zmianę konfiguracji Windows i rollback wykonał ręcznie agent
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
