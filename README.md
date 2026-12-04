Diagnostyka ścieżek IPv4 i IPv6 (`ping` i `traceroute`)

Projekt sieciowy w programie **Cisco Packet Tracer** obejmujący wykrywanie, analizę i usuwanie problemów z łącznością IPv4 oraz IPv6 w topologii wielorouterowej (`R1`, `R2`, `R3`).

## Cel projektu
* Weryfikacja konfiguracji adresacji IPv4 i IPv6 na komputerach klienckich (`PC1`–`PC4`) oraz interfejsach routerów (`R1`–`R3`)[cite: 4].
* Lokalizowanie miejsc przerwania komunikacji za pomocą `ping` oraz `tracert` / `traceroute`[cite: 2, 4].
* Analiza stanu interfejsów oraz tablic routingu na routerach i porównanie ich z dokumentacją/tabelą adresacji[cite: 4].
* Wdrożenie poprawek przywracających pełną łączność w ramach protokołu IPv4 oraz IPv6[cite: 4].

## Topologia
* **Ścieżka IPv4:** `PC1` (sieć `10.10.1.96/27`) → `S1` → `R1` → łącza szeregowe (`10.10.1.4/30`, `10.10.1.8/30`) → `R2` → `R3` → `S3` → `PC3` (sieć `10.10.1.16/28`)[cite: 2, 4].
* **Ścieżka IPv6:** `PC2` (`2001:DB8:1:1::/64`) → `S2` → `R1` → `2001:DB8:1:2::/64` → `R2` → `2001:DB8:1:3::/64` → `R3` → `S4` → `2001:DB8:1:4::/64` → `PC4`[cite: 2, 4].
* **Uwaga:** Komunikacja testowana jest osobno dla IPv4 (między hostami IPv4) oraz osobno dla IPv6 (między hostami IPv6)[cite: 2, 4].

* <img width="748" height="407" alt="image" src="https://github.com/user-attachments/assets/d4ca0e4f-4f9c-4304-bf77-39fea2091965" />


## Przebieg szukania błędu
1. **Sprawdzenie adresacji i podstawowego `ping` na hostach końcowych:** Weryfikacja adresu IP, maski/prefiksu oraz bramy domyślnej na `PC1` i `PC3` (IPv4) oraz `PC2` i `PC4` (IPv6), a następnie test `ping` między hostami[cite: 4].
2. **Śledzenie trasy (`tracert` / `traceroute`) w obu kierunkach:** Ustalenie ostatniego osiągalnego skoku (*hop*) w kierunkach `PC1 ↔ PC3` oraz `PC2 ↔ PC4`[cite: 2, 4].
3. **Przegląd interfejsów i tablic routingu na routerach (`R1`, `R2`, `R3`):** Logowanie do CLI (hasło trybu EXEC użytkownika: `cisco`, hasło trybu uprzywilejowanego EXEC: `class`) i sprawdzenie konfiguracji interfejsów oraz tras w porównaniu z tabelą adresacji[cite: 4].
4. **Namierzenie błędu i wdrożenie poprawki:** Lokalizacja niezgodności (np. błędny adres IP/maska/prefiks, zła brama domyślna, wyłączony interfejs, brak `clock rate` na stronie DCE lub brak/błędna trasa) i wprowadzenie zmian w konfiguracji[cite: 4].
5. **Ponowna weryfikacja (`ping` w obu kierunkach):** Sprawdzenie, czy łączność IPv4 i IPv6 została w pełni przywrócona[cite: 4].

## Komendy

### Na komputerach (`Command Prompt`)
```text
ipconfig /all
ping <adres_IPv4_docelowy>
tracert <adres_IPv4_docelowy>

ping <adres_IPv6_docelowy>
tracert <adres_IPv6_docelowy>
enable
show ip interface brief
show ipv6 interface brief
show ip route
show ipv6 route
show running-config
