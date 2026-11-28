# Dostęp do Raspberry Pi PcDog1

## Dane urządzenia

- hostname: `PcDog1`
- system potwierdzony zdalnie: Debian / Raspberry Pi OS, `aarch64`
- użytkownik SSH i adresy: zależne od wdrożenia; rzeczywiste wartości są w
  prywatnej dokumentacji wdrożenia i w lokalnej konfiguracji SSH klienta, nie
  w tym publicznym repozytorium.

Poniżej używane są oznaczenia zastępcze:

| Oznaczenie | Znaczenie |
| --- | --- |
| `<user>` | konto administracyjne na PcDog1 |
| `<pcdog-zerotier-ip>` | adres PcDog1 w sieci ZeroTier |
| `<pcdog-lan-ip>` | adres PcDog1 w lokalnej sieci Wi-Fi (DHCP, zmienny) |
| `172.23.254.1` | stały adres PcDog1 na [USB Service Channel](usb-service-channel.md) |
| `<adres>` | dowolny z powyższych, zależnie od używanego kanału |

## Kanały dostępu

| Kanał | Polecenie | Kiedy działa |
| --- | --- | --- |
| ZeroTier | `ssh <user>@<pcdog-zerotier-ip>` | Zdalnie, z dowolnej lokalizacji, gdy ZeroTier działa na kliencie i PcDog1 (PcDog1 potrzebuje własnego internetu przez Wi-Fi) |
| LAN/Wi-Fi | `ssh <user>@<pcdog-lan-ip>` | Tylko z tej samej sieci lokalnej; adres może się zmienić po zmianie sieci lub dzierżawy DHCP |
| USB | `ssh <user>@172.23.254.1` | Tylko gdy klient jest hostem USB PcDog1 i ma trasę `172.23.254.0/30` |

Adres IP nie jest trwałą tożsamością hosta. Preferuj istniejącą konfigurację
SSH klienta (np. alias w `~/.ssh/config`) i działający kanał. Kanał ZeroTier
był 2026-11-28 sprawdzoną ścieżką zdalnego dostępu w lokalizacji wdrożenia
(zob. [raport walidacji](field-validation-2026-11-28-service-access.md)).

## Połączenie SSH

```bash
ssh <user>@<adres>
```

Uwierzytelnianie korzysta z istniejącego klucza SSH dostępnego na komputerze developerskim. Klucza prywatnego, haseł ani zawartości `~/.ssh` nie przechowujemy w repozytorium.

Test dostępności i tożsamości (wynik musi być `PcDog1`):

```bash
ssh -o BatchMode=yes <user>@<adres> 'hostname'
```

## Diagnostyka

Jeśli połączenie przestanie działać:

1. Sprawdź, czy Raspberry Pi jest uruchomione i podłączone do właściwej sieci.
2. Dla ZeroTier sprawdź stan klienta (`zerotier-cli info`, `zerotier-cli listnetworks`)
   i trasę do `<pcdog-zerotier-ip>`; dla LAN sprawdź, czy adres jest nadal
   aktualny, np. w konfiguracji routera lub na urządzeniu.
3. Sprawdź odpowiedź urządzenia w sieci:

   ```bash
   ping -c 3 <adres>
   ```

4. Sprawdź dostępność portu SSH:

   ```bash
   nc -vz <adres> 22
   ```

5. Sprawdź, czy właściwy klucz SSH jest dostępny lokalnie i czy klient SSH go używa. Nie umieszczaj klucza prywatnego ani jego treści w repozytorium.
6. Sprawdź wpis host key bez wyłączania weryfikacji hosta:

   ```bash
   ssh-keygen -F <adres>
   ```

   Jeśli SSH zgłasza zmianę host key, potwierdź tożsamość urządzenia i aktualizuj lokalny `known_hosts` dopiero po tej weryfikacji. Nie używaj `StrictHostKeyChecking=no`.

7. Uruchom test z większą ilością informacji, nie ujawniając sekretów:

   ```bash
   ssh -vv -o BatchMode=yes <user>@<adres> 'hostname'
   ```
