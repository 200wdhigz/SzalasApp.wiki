# Dokumentacja SzalasApp

Witaj w dokumentacji systemu zarządzania sprzętem SzalasApp!

## 📚 Spis Treści

### Podstawy
1. [README.md](../README.md) - Główna dokumentacja projektu
2. [Szybki Start](Quick-Start) - Pierwsze kroki z aplikacją
3. [Architektura](Architecture) - Struktura systemu

### Zarządzanie Użytkownikami
4. [OAuth Setup](OAuth-Setup) - Konfiguracja Google i Microsoft OAuth
5. [Zarządzanie Kontami](Account-Management) - Funkcje dla użytkowników
6. [Synchronizacja Użytkowników](User-Synchronization) - Synchronizacja z Firebase

### Funkcje Systemu
7. [Zarządzanie Sprzętem](Equipment-Management) - Katalog i edycja sprzętu
8. [System Usterek](Malfunction-System) - Zgłaszanie i śledzenie usterek
9. [Eksport Danych](Data-Export) - CSV, XLSX, DOCX, PDF

### Administracja
10. [Panel Administratora](Admin-Panel) - Wszystkie funkcje admina
11. [Bezpieczeństwo](Security) - Zabezpieczenia i najlepsze praktyki
12. [Backup i Restore](Backup-and-Restore) - Kopie zapasowe danych

### Deployment
13. [Instalacja i Konfiguracja](Installation) - Szczegółowa instalacja
14. [Docker Deployment](Docker-Deployment) - Uruchomienie w kontenerze
15. [Monitoring i Logi](Monitoring-and-Logs) - Śledzenie błędów

### API i Integracje
16. [reCAPTCHA](ReCAPTCHA) - Ochrona przed botami
17. [Firebase](Firebase-Configuration) - Konfiguracja Firebase
18. [Email SMTP](Email-SMTP) - Konfiguracja powiadomień email

### Rozszerzenia
19. [Changelog](Changelog) - Historia zmian
20. [FAQ](FAQ) - Najczęściej zadawane pytania
21. [Rozwiązywanie Problemów](Troubleshooting) - Typowe problemy

### Dla Deweloperów
22. [Rozwój Aplikacji](Development) - Środowisko deweloperskie
23. [Testy](Testing) - Strategia testowania
24. [Contributing](Contributing) - Jak kontrybuować
25. [Zarządzanie Zależnościami](Dependencies-Guide) - Poetry i pip
26. [Podsumowanie Funkcji](Feature-Summary) - Wszystkie funkcje

---

### Najczęściej Używane
- [Instalacja krok po kroku](Installation)
- [Konfiguracja OAuth](OAuth-Setup)
- [Zarządzanie użytkownikami](Admin-Panel)
- [FAQ](FAQ)

### Dla Administratorów
- [Panel Administratora](Admin-Panel)
- [Bezpieczeństwo](Security)
- [Backup](Backup-and-Restore)
- [Monitoring](Monitoring-and-Logs)

### Dla Użytkowników
- [Szybki Start](Quick-Start)
- [Zarządzanie Kontem](Account-Management)
- [Zgłaszanie Usterek](Malfunction-System)

### Dla Deweloperów
- [Architektura](Architecture)
- [Rozwój](Development)
- [Testy](Testing)

## 📖 Jak Czytać Dokumentację

### Jesteś Nowym Użytkownikiem?
Zacznij od:
1. [README.md](../README.md) - Przegląd projektu
2. [Szybki Start](Quick-Start) - Pierwsze kroki
3. [Zarządzanie Kontami](Account-Management) - Twoje konto

### Jesteś Administratorem?
Przeczytaj:
1. [Instalacja](Installation) - Setup środowiska
2. [OAuth Setup](OAuth-Setup) - Konfiguracja logowania
3. [Panel Administratora](Admin-Panel) - Wszystkie funkcje
4. [Bezpieczeństwo](Security) - Zabezpieczenia

### Jesteś Deweloperem?
Zobacz:
1. [Architektura](Architecture) - Struktura systemu
2. [Rozwój](Development) - Setup deweloperski
3. [Contributing](Contributing) - Zasady kontrybuowania

## 🆕 Co Nowego?

### Wersja 1.1.1 (2026-01-01)
- ✅ Synchronizacja użytkowników z Firebase Auth
- ✅ Usuwanie użytkowników z aplikacji
- ✅ Samodzielna zmiana hasła/emaila
- ✅ Email notifications przy resecie hasła
- ✅ Inteligentne komunikaty błędów logowania

Zobacz pełny [Changelog](Changelog)

## 📞 Wsparcie

### Masz Problem?
1. Sprawdź [FAQ](FAQ)
2. Zobacz [Rozwiązywanie Problemów](Troubleshooting)
3. Przejrzyj logi aplikacji

### Znalazłeś Bug?
1. Sprawdź czy już zgłoszony w Issues
2. Zgłoś nowy issue z opisem
3. Dołącz logi i kroki reprodukcji

### Masz Pomysł?
1. Sprawdź roadmap projektu
2. Otwórz discussion z propozycją
3. Czytaj [Contributing](Contributing)

## 🔗 Zewnętrzne Zasoby

- [Firebase Documentation](https://firebase.google.com/docs)
- [Google OAuth Guide](https://developers.google.com/identity/protocols/oauth2)
- [Microsoft OAuth Guide](https://docs.microsoft.com/en-us/azure/active-directory/develop/)
- [Flask Documentation](https://flask.palletsprojects.com/)
- [Bootstrap 5 Docs](https://getbootstrap.com/docs/5.0/)

## 📝 Notacja

W dokumentacji używamy następujących oznaczeń:

- ✅ - Zaimplementowane
- ⚠️ - Wymaga uwagi
- ❌ - Nie zalecane
- 💡 - Wskazówka
- 🔒 - Związane z bezpieczeństwem
- 📧 - Wymaga konfiguracji SMTP
- 🔑 - Wymaga uprawnień admina
- 🆕 - Nowa funkcja

## 📄 Licencja

Ten projekt i jego dokumentacja są dostępne na licencji określonej w pliku LICENSE.

---

**Ostatnia aktualizacja:** 2026-01-01  
**Wersja dokumentacji:** 1.1.0  
**Wersja aplikacji:** 1.1.1

