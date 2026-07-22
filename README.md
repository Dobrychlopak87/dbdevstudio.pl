# dbdevstudio.pl
Budowa manus
1. Rozpakuj: unzip dbdevstudio-minimal.zip
2. Przeczytaj: dokumentacja/README.md
3. Przeczytaj: 
dokumentacja/INSTRUKCJE-WZNOWIENIA.md
4. Przeczytaj materiały: materialy/1-prompt.md , 
2-README.txt , 3-specyfikacja-dbdevstudio.md
5. Skopiuj moje-pliki/ do 
/home/ubuntu/dbdevstudio/client/ i /server/
6. Uruchom: pnpm install && pnpm dev
7. Kontynuuj od Fazy 3

DBDevStudio Website — Checkpoint Sesji
🎯 Główny Cel Projektu
Zbudować kompletną stronę biznesową studia projektowo-programistycznego (DBDevStudio) z siedzibą w Krosnie Odrzańskim, zawierającą:

18 stron publicznych (spec 1.2) w języku polskim bez diakrytyków w URL-ach
Panel klienta (/strefa-klienta) z logowaniem, profilem, projektami, plikami, wiadomościami
Panel admina (/panel-admina) do zarządzania klientami, projektami, wiadomościami, plikami
Backend PHP/SQLite z autentykacją, systemem wiadomości, uploadem plików
SEO, dostępność (WCAG 2.1 AA), bezpieczeństwo (CSRF, rate limiting, GDPR cookies)
Wszystkie treści z kopii strony (bez wymyślania)
📍 Obecny Etap (Koniec Sesji 1)
✅ Ukończone:
Infrastruktura & Setup:

✅ Inicjalizacja webdev projektu (React 19 + Tailwind 4 + tRPC 11 + Express + MySQL)
✅ Struktura katalogów (client/src/{pages,components,data,hooks})
✅ Plik todo.md z pełnym planem projektu
Design System (Spec 6):

✅ CSS variables: kolory (primary #2563EB, secondary #7C3AED, gradient 135deg)
✅ Typografia: Inter (woff2) załadowana lokalnie z /public/fonts/
✅ Spacing: 9 tokenów (4px - 120px)
✅ Border radius: 5 wariantów (6px - 9999px)
✅ Shadows: 4 warianty
✅ Easing functions: ease-out, ease-in-out
✅ Animacje: fade-in-up, float, bounce-arrow, slide-in-right
✅ Obsługa prefers-reduced-motion (spec 7.6)
✅ Focus-visible dla dostępności (spec 8.4)
HTML & Meta Tags:

✅ <html lang="pl"> (spec P11)
✅ og:locale="pl_PL" (spec 8.3)
✅ Meta description, OG tags
✅ Analytics script (Umami)
Routing (Spec 1.2):

✅ App.tsx z 18 routami
✅ Wszystkie page components (stub files, gotowe do implementacji)
Komponenty Layout:

✅ Header.tsx — sticky header z mega-menu (3 kolumny usług), mobile hamburger
✅ Footer.tsx — 3 kolumny (O studio, Usługi, Newsletter) + pasek prawny (bez duplikacji menu)
✅ Container.tsx — responsive container utility
Strona Główna (Home.tsx):

✅ Hero section (100dvh, gradient, animated background, scroll indicator)
✅ Trust bar (logo slider placeholder)
✅ Studio section (2 kolumny, benefits)
✅ Services section (3×3 grid, 9 usług)
✅ Process section (6-step timeline)
✅ Portfolio section (4 projekty)
✅ Pricing section (3 tiers z "POPULARNE" badge)
✅ FAQ section (4 z 8 pytań, accordion)
✅ CTA section
Data Layer:

✅ data/content.ts — wszystkie treści ekstrahowane z kopii strony (spec 10.3)
siteData (company, hero, services, process, studio, faq, pricing, cta, contact, about, privacy, terms, notFound)
portfolioProjects (4 projekty)
blogPosts (5 artykułów)
trustBarLogos
📂 Struktura Archiwum
dbdevstudio-checkpoint/
├── README.md (ten plik)
├── INSTRUKCJE-WZNOWIENIA.md (szczegółowe kroki)
├── projekt-webdev/
│   ├── client/
│   │   ├── src/
│   │   │   ├── pages/ (17 stub files + Home.tsx)
│   │   │   ├── components/
│   │   │   │   ├── layout/ (Header, Footer, Container)
│   │   │   │   ├── sections/ (puste, do implementacji)
│   │   │   │   ├── account/ (puste, do implementacji)
│   │   │   │   ├── admin/ (puste, do implementacji)
│   │   │   │   └── ui/ (pre-built shadcn/ui components)
│   │   │   ├── data/
│   │   │   │   └── content.ts (wszystkie treści)
│   │   │   ├── hooks/
│   │   │   ├── utils/
│   │   │   ├── App.tsx (routing dla 18 stron)
│   │   │   ├── index.css (design system + animacje)
│   │   │   └── main.tsx
│   │   ├── index.html (lang="pl", meta tags)
│   │   └── public/
│   │       └── fonts/
│   │           └── inter.woff2
│   ├── server/
│   │   ├── routers.ts (tRPC routers)
│   │   ├── db.ts (database helpers)
│   │   └── _core/ (framework plumbing)
│   ├── drizzle/
│   │   └── schema.ts (database schema)
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   ├── todo.md (pełny plan projektu)
│   └── .gitignore
│
├── materialy-od-uzytkownika/
│   ├── 1-prompt.md (instrukcja wykonawcza)
│   ├── 2-README.txt (ogólne wytyczne)
│   ├── 3-specyfikacja-dbdevstudio.md (kompletna specyfikacja)
│   ├── kopia-strony/ (pełna kopia strony HTML)
│   │   ├── index.html
│   │   ├── uslugi/
│   │   ├── portfolio/
│   │   ├── kontakt/
│   │   ├── faq/
│   │   └── ... (inne strony)
│   └── assets/ (grafiki, czcionki)
│
└── dokumentacja/
    └── (puste, do uzupełnienia w następnych sesjach)
🚀 Instrukcje Wznowienia (Sesja 2+)
Krok 1: Zapoznanie się z Materiałami
Obowiązkowa kolejność czytania:

Ten plik (README.md) — kontekst i status
INSTRUKCJE-WZNOWIENIA.md — szczegółowe kroki techniczne
materialy-od-uzytkownika/1-prompt.md — instrukcja wykonawcza
materialy-od-uzytkownika/2-README.txt — wytyczne ogólne
materialy-od-uzytkownika/3-specyfikacja-dbdevstudio.md — kompletna specyfikacja (NAJWAŻNIEJSZE!)
projekt-webdev/todo.md — plan projektu z checklistą
projekt-webdev/client/src/data/content.ts — wszystkie dane
Krok 2: Setup Projektu
# Rozpakuj archiwum
unzip dbdevstudio-checkpoint.zip -d /home/ubuntu/

# Przejdź do projektu
cd /home/ubuntu/dbdevstudio-checkpoint/projekt-webdev

# Zainstaluj zależności
pnpm install

# Uruchom dev server
pnpm dev
Krok 3: Wznowienie Pracy
Po zapoznaniu się z materiałami, przejdź do INSTRUKCJE-WZNOWIENIA.md aby kontynuować od punktu gdzie skończyłem.

📋 Co Zostało Zrobione w Sesji 1
Faza 1: Rozpakowanie & Zapoznanie
✅ Rozpakowano archiwum dbdevstudio-materialy-dla-agenta.zip
✅ Przeczytano w kolejności: 1-prompt.md, 2-README.txt, 3-specyfikacja-dbdevstudio.md
✅ Zapoznano się z umiejętnością dbdevstudio-website-builder
Faza 2: Inicjalizacja & Design System
✅ Inicjalizacja webdev projektu z scaffoldem web-db-user
✅ Konfiguracja CSS design system (spec 6)
✅ Załadowanie czcionki Inter lokalnie (RODO-compliant)
✅ Ustawienie lang="pl" i og:locale="pl_PL"
✅ Tworzenie todo.md
Faza 3: Routing & Komponenty Layout
✅ Routing dla 18 stron w App.tsx
✅ Komponenty: Header, Footer, Container
✅ Stub files dla wszystkich 17 pozostałych stron
Faza 4: Data Layer
✅ Stworzenie data/content.ts z wszystkimi treściami z kopii strony
Faza 5: Strona Główna
✅ Implementacja Home.tsx z wszystkimi sekcjami
🔄 Co Trzeba Zrobić (Sesja 2+)
Faza 3: Implementacja Pozostałych 17 Stron
Strony do implementacji (w kolejności):

Usługi (/uslugi)

[ ] ServicesPage.tsx — lista wszystkich 9 usług
[ ] ServiceDetailPage.tsx — szczegóły każdej usługi (9 wariantów)
Proces (/proces)

[ ] ProcessPage.tsx — 6-step timeline z opisami
Portfolio (/projekty)

[ ] PortfolioPage.tsx — lista 4 projektów
[ ] ProjectDetailPage.tsx — case study dla każdego projektu (4 warianty)
Oferta (/oferta)

[ ] PricingPage.tsx — 3 pakiety z porównaniem
FAQ (/faq)

[ ] FAQPage.tsx — wszystkie 8 pytań w accordion
Blog (/blog)

[ ] BlogPage.tsx — lista 5 artykułów
[ ] BlogPostPage.tsx — artykuł (5 wariantów)
O nas (/o-nas)

[ ] AboutPage.tsx — historia, zespół, wartości
Kontakt (/kontakt)

[ ] ContactPage.tsx — formularz kontaktowy z CSRF tokenem
Strefa klienta (/strefa-klienta)

[ ] ClientAreaPage.tsx — login/register
[ ] 4 taby: Moje Konto, Moje Projekty, Pliki i Faktury, Wiadomości
Reset hasła (/reset-hasla)

[ ] PasswordResetPage.tsx — formularz reset hasła
Panel admina (/panel-admina)

[ ] AdminPage.tsx — role-based access control
[ ] 4 moduły: Zapytania i projekty, Klienci, Wiadomości, Pliki klientów
Strony prawne

[ ] PrivacyPage.tsx — polityka prywatności
[ ] TermsPage.tsx — regulamin
[ ] NotFound.tsx — 404 (już istnieje)
Faza 4: Backend & Database
[ ] Rozszerzenie schematu Drizzle (users z role, projects, leads, conversations, messages, auth_tokens, rate_limits)
[ ] tRPC routers: auth (register, login, logout, verify email, reset password)
[ ] tRPC routers: projects (list, create, update, delete)
[ ] tRPC routers: messages (list, send, mark as read)
[ ] tRPC routers: files (upload, download, delete)
[ ] tRPC routers: admin (list clients, list projects, etc.)
[ ] Implementacja CSRF tokenów
[ ] Rate limiting per IP
[ ] Email notifications
[ ] Honeypot field validation
Faza 5: SEO, Dostępność & Bezpieczeństwo
[ ] Meta tags i OG tags dla każdej strony
[ ] Schema.org: LocalBusiness, Service, FAQPage, BreadcrumbList
[ ] Generowanie sitemap.xml (exclude /panel-admina)
[ ] Generowanie robots.txt
[ ] GDPR cookie consent banner
[ ] WCAG 2.1 AA contrast ratios
[ ] Aria-labels, aria-expanded, aria-controls
[ ] Skip-to-content link
[ ] Alt text dla wszystkich obrazów
[ ] Lazy loading dla obrazów
[ ] Performance optimization (LCP < 2.5s, INP < 200ms, CLS < 0.1)
Faza 6: Finalizacja & Checkpoint
[ ] Usunięcie TODO komentarzy i console.log
[ ] Weryfikacja wszystkich 18 URL-ów
[ ] Weryfikacja bezpieczeństwa (CSRF, rate limiting, path-traversal protection)
[ ] Weryfikacja dostępności (keyboard navigation, focus states)
[ ] Testowanie responsywności (mobile, tablet, desktop)
[ ] Utworzenie zasoby-graficzne/ folderu z manifest-grafik.md
[ ] Wgranie do webdev i zrobienie checkpoint'a
🔑 Kluczowe Informacje
Specyfikacja (Spec 3-specyfikacja-dbdevstudio.md)
Sekcje 1-2: Struktura stron

Spec 1.2: Dokładna lista 18 URL-ów (bez diacrytyków)
Spec 2.1-2.3: Header, mega-menu, footer
Sekcja 3: Strona główna

Spec 3: Wszystkie sekcje (Hero, Trust Bar, Studio, Services, Process, Portfolio, Pricing, FAQ, CTA)
Sekcja 4-5: Panel klienta & Admin

Spec 4.1-4.2: 4 taby panelu klienta
Spec 5.1-5.2: 4 moduły panelu admina
Sekcja 6: Design System

Spec 6.1: Kolory (primary #2563EB, secondary #7C3AED, gradient 135deg)
Spec 6.2: Typografia (Inter, scaling)
Spec 6.3: Spacing (8 tokenów)
Spec 6.4: Radius, shadows
Sekcja 7: Animacje

Spec 7.1: Scroll-reveal animations
Spec 7.6: prefers-reduced-motion support
Sekcja 8: SEO & Dostępność

Spec 8.1-8.3: Meta tags, OG, Schema.org, lang="pl"
Spec 8.4: Focus-visible, aria-labels
Spec 8.5-8.6: Keyboard navigation, alt text
Sekcja 9: Bezpieczeństwo

Spec 9.1: CSRF tokens
Spec 9.2: Rate limiting
Spec 9.3: Bcrypt hashing
Spec 9.4: Path-traversal protection
Spec 9.5: MIME type validation
Spec 9.6: Honeypot fields
Spec 9.7: GDPR cookie consent
Sekcja 10: Treści

Spec 10.3: Wszystkie treści z kopii strony (bez wymyślania!)
📝 Notatki Techniczne
Architektura
Frontend: React 19 + Tailwind 4 + tRPC hooks
Backend: Express 4 + tRPC 11 + Drizzle ORM
Database: MySQL (z Manus)
Auth: Manus OAuth (już wdrożone w template)
File Storage: S3 (via storagePut() helper)
Styling: Tailwind CSS 4 z OKLCH colors + custom CSS variables
Ścieżki Plików
Pages: /client/src/pages/*.tsx
Components: /client/src/components/{layout,sections,account,admin,ui}/*.tsx
Data: /client/src/data/content.ts
Styles: /client/src/index.css
Backend: /server/routers.ts, /server/db.ts
Schema: /drizzle/schema.ts
Ważne Konwencje
Treści: Zawsze z data/content.ts (nigdy nie wymyślać)
URL-e: Polskie bez diacrytyków (spec 1.2)
Komponenty: Używać <Container> dla responsywności
Animacje: Szanować prefers-reduced-motion
Dostępność: Zawsze focus-visible, aria-labels, alt na obrazach
Bezpieczeństwo: CSRF na formularzach, rate limiting na auth, honeypot fields
✅ Checklist Przed Wznowieniem
[ ] Przeczytaj README.md (ten plik)
[ ] Przeczytaj INSTRUKCJE-WZNOWIENIA.md
[ ] Przeczytaj materiały od użytkownika w kolejności (1, 2, 3)
[ ] Przeczytaj todo.md
[ ] Przeczytaj content.ts
[ ] Uruchom pnpm dev i sprawdź, czy strona główna się wyświetla
[ ] Zapoznaj się z strukturą projektu
[ ] Zacznij od Fazy 3 (implementacja pozostałych stron)
📞 Kontakt & Support
Jeśli coś nie działa:

Sprawdź .manus-logs/devserver.log
Sprawdź TypeScript errors (pnpm check)
Sprawdź, czy wszystkie importy są poprawne
Sprawdź todo.md czy zadanie jest na liście
Ostatnia aktualizacja: 2026-07-22 20:00 UTC+2
Status: Faza 2 ukończona, Faza 3 gotowa do rozpoczęcia
Następny checkpoint: Po Fazie 6 (finalizacja)
