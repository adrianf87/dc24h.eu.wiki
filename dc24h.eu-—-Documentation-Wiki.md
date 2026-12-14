
# 🌐 dc24h.eu

### Direct Connect Hub — ADC / ADCS — IPv4 / IPv6

[![Build](https://github.com/adrianf87/dc24h.eu/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/adrianf87/dc24h.eu/actions/workflows/build.yml)
![C++](https://img.shields.io/badge/C%2B%2B-20-blue)
![Protocol](https://img.shields.io/badge/Protocol-ADC%20%2F%20ADCS-blue)
![Database](https://img.shields.io/badge/Database-MariaDB-orange)
![Status](https://img.shields.io/badge/Status-Release%20Candidate-yellow)

---

## 👋 Witamy w dokumentacji dc24h.eu

**dc24h.eu** to oprogramowanie serwerowe sieci Direct Connect, rozwijane z wykorzystaniem C++20, obsługujące protokoły ADC i ADCS oraz komunikację IPv4 i IPv6.

Projekt obejmuje serwer huba, panel administracyjny WebAdmin, zarządzanie użytkownikami, kontrolę dostępu, bezpieczeństwo oraz narzędzia instalacyjne i administracyjne.

## 📦 Informacje o projekcie

| Parametr | Wartość |
|---|---|
| Projekt | dc24h.eu |
| Wersja kodu | 0.9.20-rc.2+build.72 |
| Etap rozwoju | Release Candidate 2 |
| Język serwera | C++20 |
| Protokoły | ADC / ADCS |
| Sieć | IPv4 / IPv6 |
| Baza danych | MariaDB |
| Szyfrowanie | OpenSSL / TLS |
| WebAdmin | React / TypeScript |
| Backend WebAdmin | Node.js 24 LTS |
| Serwer WWW | Apache2 |
| Zarządzanie usługami | systemd |

> [!IMPORTANT]
> Aktualna wersja jest wersją testową.
> Wdrożenie produkcyjne wymaga zakończenia
> procedur akceptacyjnych i zgody Ownera.

## 🚀 Najważniejsze funkcje

- Obsługa protokołów ADC i ADCS.
- Komunikacja IPv4 oraz IPv6.
- Uwierzytelnianie użytkowników.
- Zarządzanie kontami i uprawnieniami.
- System siedmiu rang RBAC.
- Moderacja oraz trwałe blokady użytkowników.
- Obsługa blokad adresów IP i CIDR.
- Panel administracyjny WebAdmin.
- Instalator przeglądarkowy i terminalowy.
- Rejestrowanie zdarzeń i audyt.
- Procedury tworzenia kopii zapasowych i odzyskiwania.
- Automatyczne testy GitHub Actions.

## 📚 Centrum dokumentacji

| Temat | 🇵🇱 Polski | 🇺🇸 English |
|---|---|---|
| Dokumentacja | [PL](https://github.com/adrianf87/dc24h.eu/tree/main/doc/pl) | [EN](https://github.com/adrianf87/dc24h.eu/tree/main/doc/us) |
| Instalacja | [PL](https://github.com/adrianf87/dc24h.eu/blob/main/doc/pl/INSTALLATION.md) | [EN](https://github.com/adrianf87/dc24h.eu/blob/main/doc/us/INSTALLATION.md) |
| Architektura | [PL](https://github.com/adrianf87/dc24h.eu/blob/main/doc/pl/ARCHITECTURE.md) | [EN](https://github.com/adrianf87/dc24h.eu/blob/main/doc/us/ARCHITECTURE.md) |
| Bezpieczeństwo | [PL](https://github.com/adrianf87/dc24h.eu/blob/main/doc/pl/SECURITY.md) | [EN](https://github.com/adrianf87/dc24h.eu/blob/main/doc/us/SECURITY.md) |
| Polecenia huba | [PL](https://github.com/adrianf87/dc24h.eu/blob/main/doc/pl/HUB_COMMANDS.md) | [EN](https://github.com/adrianf87/dc24h.eu/blob/main/doc/us/HUB_COMMANDS.md) |
| Uprawnienia | [PL](https://github.com/adrianf87/dc24h.eu/blob/main/doc/pl/PERMISSIONS.md) | [EN](https://github.com/adrianf87/dc24h.eu/blob/main/doc/us/PERMISSIONS.md) |
| Aktualizacja | [PL](https://github.com/adrianf87/dc24h.eu/blob/main/doc/pl/SERVER_UPGRADE.md) | [EN](https://github.com/adrianf87/dc24h.eu/blob/main/doc/us/SERVER_UPGRADE.md) |
| Certyfikaty TLS | [PL](https://github.com/adrianf87/dc24h.eu/blob/main/doc/pl/TLS_AUTO_RENEWAL.md) | [EN](https://github.com/adrianf87/dc24h.eu/blob/main/doc/us/TLS_AUTO_RENEWAL.md) |
| Testowanie | [PL](https://github.com/adrianf87/dc24h.eu/blob/main/doc/pl/TESTING.md) | [EN](https://github.com/adrianf87/dc24h.eu/blob/main/doc/us/TESTING.md) |
| Akceptacja RC.2 | [PL](https://github.com/adrianf87/dc24h.eu/blob/main/doc/pl/RC2_ACCEPTANCE.md) | [EN](https://github.com/adrianf87/dc24h.eu/blob/main/doc/us/RC2_ACCEPTANCE.md) |

## 👥 Hierarchia użytkowników

| Ranga | Rola |
|---|---|
| Guest | Gość |
| Registered | Zarejestrowany użytkownik |
| VIP | Użytkownik VIP |
| Moderator | Moderator |
| Operator | Operator huba |
| Administrator | Administrator |
| Owner | Właściciel |

Szczegółowy zakres uprawnień określa
polityka RBAC projektu.

## 🖥️ Platformy systemowe

Macierz testowa GitHub Actions obejmuje:

- Ubuntu 22.04 LTS
- Ubuntu 24.04 LTS
- Ubuntu 26.04 LTS

Historia wdrożeń Debian 13 jest dokumentowana
oddzielnie.

## 🛡️ Bezpieczeństwo

Bezpieczeństwo projektu obejmuje szyfrowanie TLS,
kontrolę dostępu RBAC, uwierzytelnianie wieloskładnikowe
WebAdmin, audyt oraz izolację lokalnych usług.

Nie należy publikować kluczy prywatnych, haseł,
tokenów ani poufnych plików konfiguracyjnych.

## 🧪 Rozwój i jakość oprogramowania

- [GitHub Actions](https://github.com/adrianf87/dc24h.eu/actions)
- [Historia zmian](https://github.com/adrianf87/dc24h.eu/blob/main/CHANGELOG.md)
- [Wydania](https://github.com/adrianf87/dc24h.eu/releases)
- [Zgłoszenia błędów](https://github.com/adrianf87/dc24h.eu/issues)
- [Pull Requests](https://github.com/adrianf87/dc24h.eu/pulls)
- [Licencja](https://github.com/adrianf87/dc24h.eu/blob/main/LICENSE)

## 🔗 Przydatne odnośniki

- [Repozytorium projektu](https://github.com/adrianf87/dc24h.eu)
- [README](https://github.com/adrianf87/dc24h.eu/blob/main/README.md)
- [Dokumentacja techniczna](https://github.com/adrianf87/dc24h.eu/tree/main/doc)
- [GitHub Wiki](https://github.com/adrianf87/dc24h.eu/wiki)

---

**dc24h.eu — Direct Connect Hub**

Maintainer: [adrianf87](https://github.com/adrianf87)