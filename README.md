# AutoApp

**Digitální garáž a servisní knížka pro osobní a rodinná auta.**

Tankování se skutečnou spotřebou, servisní historie s fakturami, výdaje, připomínky STK a servisu e-mailem, sdílení auta s rodinou nebo servisem a export do PDF a Excelu. Funguje na mobilu u pumpy i na počítači.

> Maturitní práce · Střední průmyslová škola Vlašim · obor Informační technologie pro průmysl · 2027

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-7-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

<!-- Sem vlož snímky obrazovky, např.:
<p align="center">
  <img src="docs/screenshots/garaz.png" width="70%" alt="Garáž">
  <img src="docs/screenshots/tankovani-mobil.png" width="25%" alt="Tankování na mobilu">
</p>
-->

## Obsah

- [Funkce](#funkce)
- [Architektura](#architektura)
- [Technologie](#technologie)
- [Rychlé spuštění](#rychlé-spuštění)
- [Struktura projektu](#struktura-projektu)
- [Skripty a testy](#skripty-a-testy)
- [Proměnné prostředí](#proměnné-prostředí)
- [Zabezpečení](#zabezpečení)
- [Vystřižení auta z fotky](#vystřižení-auta-z-fotky)
- [Nasazení na server s Apachem](#nasazení-na-server-s-apachem)
- [Známá omezení a plány](#známá-omezení-a-plány)

## Funkce

| | |
| --- | --- |
| 🚗 **Garáž** | Více aut na „stáních“ v patrové garáži, kontrolka u každého auta upozorní na blížící se termín. |
| ⛽ **Tankování** | Rychlý zápis na mobilu (předvyplněný tachometr, oblíbené pumpy), spotřeba počítaná metodou plná–plná, vážená ujetými kilometry. |
| 🔧 **Servis a výdaje** | Servisní záznamy s fakturou nebo fotkou, výdaje v 8 kategoriích (pneumatiky, pojištění, STK, dálniční známka…). |
| ⏰ **Připomínky** | STK, emise, pojištění, olej, pneumatiky podle data nebo kilometrů; e-mail 14 dní nebo 1 000 km předem. |
| 👥 **Sdílení** | Auto lze nasdílet dalšímu uživateli jako **spolumajitel** nebo **servis**. |
| 📊 **Statistiky a mapa** | Grafy nákladů a spotřeby, mapa míst tankování a servisů (OpenStreetMap). |
| 📄 **Export** | Servisní knížka do PDF (s českou diakritikou), náklady do Excelu. |
| 🔎 **VIN** | Po zadání VIN se doplní značka, model a rok (NHTSA vPIC). |
| ✂️ **Fotka bez pozadí** | Z fotky auta se automaticky odstraní pozadí (model ISNet běží přímo v Node.js). |
| 🌗 **Pohodlí** | Světlý i tmavý režim, česká lokalizace, nápověda s vyhledáváním, hlášení chyb a recenze. |

## Architektura

```mermaid
flowchart LR
    B["Prohlížeč<br/>React + TypeScript"] -- HTTPS --> A["Apache<br/>statický frontend + proxy /api"]
    A -- "/api" --> E["Backend<br/>Node.js + Express"]
    E -- Prisma --> D[("PostgreSQL")]
    E --> C["Cloudinary<br/>fotky a faktury"]
    E --> R["Resend<br/>e-maily"]
    E --> N["NHTSA vPIC<br/>dekódování VIN"]
    E --> O["Nominatim<br/>vyhledání míst"]
```

Prohlížeč nikdy nemluví s databází ani s Cloudinary přímo. Každý požadavek projde backendem, který ověří přihlášení (JWT) a oprávnění k autu.

## Technologie

| Část | Použito |
| --- | --- |
| **Frontend** | React 19, TypeScript, Vite 8, Tailwind CSS 4, React Router 7, TanStack Query, Axios, Recharts, Leaflet |
| **Backend** | Node.js, Express 5, Prisma 7, PostgreSQL, JWT, bcrypt, helmet, express-rate-limit, multer, node-cron |
| **Exporty a obrázky** | PDFKit, ExcelJS, sharp, onnxruntime-node (ISNet) |
| **Externí služby** | Cloudinary, Resend, NHTSA vPIC API, OpenStreetMap Nominatim |
| **Provoz** | Linux, Apache, systemd, Let's Encrypt (certbot), denní zálohy `pg_dump` |

## Rychlé spuštění

Potřebuješ **Node.js 20+** a **PostgreSQL**.

```bash
git clone https://github.com/KremlaK/MaturitnipraceKulakovsky.git
cd MaturitnipraceKulakovsky
```

**Backend:**

```bash
cd backend
cp .env.example .env        # vyplň DATABASE_URL a JWT_SECRET (viz níže)
npm install
npx prisma migrate deploy   # vytvoří tabulky
npm run model:download      # model pro vystřižení auta z fotky (~180 MB, jen jednou, nepovinné)
npm run dev                 # http://localhost:5000
```

**Frontend** (v druhém terminálu):

```bash
cd frontend
cp .env.example .env
npm install
npm run dev                 # http://localhost:5173
```

> [!TIP]
> Bez `RESEND_API_KEY` se při vývoji e-maily (ověření, obnova hesla) jen vypíšou do konzole backendu. Odkaz z nich jde rovnou otevřít.

## Struktura projektu

```
backend/
├── server.js          # Express aplikace, middleware, registrace routes
├── config.js          # načtení a kontrola proměnných prostředí
├── routes/            # REST API: auth, cars, fuel, service, expenses, reminders,
│                      # photos, shares, stats, export, map, stations, feedback, vin…
├── middleware/        # ověření JWT, limity požadavků, příjem souborů
├── utils/             # přístup k autu, e-maily, Cloudinary, výpočet spotřeby, vystřižení fotky
├── jobs/              # denní kontrola připomínek (node-cron, 8:00)
├── prisma/            # schema.prisma + migrace
├── tests/             # automatické testy (node:test)
└── fonts/             # DejaVu pro PDF s diakritikou
frontend/
└── src/
    ├── pages/         # stránky (garáž, auto, kniha údržby, mapa, účet, nápověda…)
    ├── components/    # opakovaně použité části a formuláře
    ├── api/           # volání API, jedna oblast = jeden soubor
    └── context/       # přihlášení, světlý/tmavý režim
```

## Skripty a testy

| Kde | Příkaz | Co dělá |
| --- | --- | --- |
| backend | `npm run dev` | vývojový server s automatickým restartem (nodemon) |
| backend | `npm start` | produkční spuštění |
| backend | `npm test` | automatické testy (výpočet spotřeby, připomínky, e-maily, kontrola souborů) |
| backend | `npm run model:download` | stažení modelu ISNet do `backend/models/` |
| frontend | `npm run dev` | vývojový server Vite |
| frontend | `npm run build` | kontrola TypeScriptu a produkční build do `frontend/dist` |
| frontend | `npm run lint` | ESLint |

## Proměnné prostředí

Všechny jsou popsané v [`backend/.env.example`](backend/.env.example) a [`frontend/.env.example`](frontend/.env.example).

| Proměnná | Povinná | Význam |
| --- | :---: | --- |
| `DATABASE_URL` | ✅ | připojení k PostgreSQL |
| `JWT_SECRET` | ✅ | náhodný klíč, aspoň 32 znaků |
| `FRONTEND_URL` | ✅ v produkci | adresa frontendu pro CORS a odkazy v e-mailech (`https://`) |
| `PORT` | | port backendu, výchozí 5000 |
| `TRUST_PROXY` | | `1` za Apachem, aby limity viděly skutečnou IP |
| `RESEND_API_KEY`, `EMAIL_FROM` | | odesílání e-mailů |
| `ADMIN_EMAIL` | | kam posílat upozornění na hlášení chyb |
| `CLOUDINARY_*` | | úložiště fotek a faktur |
| `NOMINATIM_CONTACT` | | kontakt vyžadovaný pravidly OpenStreetMap Nominatim |
| `VITE_API_URL` | | (frontend) adresa API, za Apachem stačí `/api` |

> [!WARNING]
> Soubory `.env` jsou v `.gitignore` a **nikdy nepatří do gitu**. Server se odmítne spustit, když chybí `DATABASE_URL`, `JWT_SECRET` je kratší než 32 znaků nebo v produkci `FRONTEND_URL` nezačíná `https://`.

## Zabezpečení

- Hesla jako bcrypt otisk (12 kol). Odkazy pro ověření e-mailu a obnovu hesla se ukládají jen jako SHA-256 otisk a jsou jednorázové a časově omezené.
- Změna nebo obnova hesla zneplatní všechna dříve vydaná přihlášení (`tokenVersion`).
- Omezení počtu pokusů: přihlášení 10 neúspěšných / 15 min, registrace a e-maily 10 / h, celé API 300 / min na IP.
- Každý dotaz ověří, že uživatel je majitel auta nebo má auto nasdílené. Cizí auto vrací 404, takže nejde zjistit, že existuje.
- CORS jen pro `FRONTEND_URL`, bezpečnostní hlavičky (helmet), limit velikosti požadavků.
- Nahrané soubory se kontrolují podle obsahu (JPEG, PNG, WEBP, PDF do 10 MB). Odkazy na soubory se přijímají jen z vlastního Cloudinary účtu.
- Upozornění e-mailem chodí jen na ověřené adresy.

## Vystřižení auta z fotky

Když uživatel nahraje fotku auta, backend z ní odstraní pozadí (model ISNet přes `onnxruntime-node`, bez Pythonu) a vystřižené auto postaví do stání v garáži. Model se stahuje příkazem `npm run model:download` do `backend/models/` (je v `.gitignore`).

- Bez modelu aplikace funguje dál, jen se v garáži místo fotky ukáže kresba auta podle typu karoserie.
- Jedna fotka trvá 3–4 s (běžné CPU), špička paměti je kolem 1,2 GB a model pak zůstává načtený. Server proto potřebuje aspoň **2 GB RAM**. Fotky se zpracovávají vždy po jedné.

## Nasazení na server s Apachem

<details>
<summary><b>Podrobný postup (systemd, Apache, HTTPS, zálohy)</b></summary>

1. **Backend** běží jako služba (systemd), Apache před ním dělá HTTPS a přeposílá `/api`.

   `backend/.env` v produkci:
   ```
   NODE_ENV=production
   FRONTEND_URL=https://autoapp.example.cz
   TRUST_PROXY=1
   ```

   `/etc/systemd/system/autoapp.service`:
   ```ini
   [Unit]
   Description=AutoApp API
   After=network.target postgresql.service

   [Service]
   WorkingDirectory=/var/www/autoapp/backend
   ExecStart=/usr/bin/node server.js
   Restart=always
   User=www-data
   Environment=NODE_ENV=production

   [Install]
   WantedBy=multi-user.target
   ```
   ```bash
   sudo systemctl enable --now autoapp
   ```

2. **Frontend** se sestaví s API na stejné doméně:
   ```bash
   cd frontend && VITE_API_URL=/api npm run build   # výsledek v frontend/dist
   ```

3. **Apache** (`sudo a2enmod proxy proxy_http rewrite headers ssl`):
   ```apache
   <VirtualHost *:80>
       ServerName autoapp.example.cz
       DocumentRoot /var/www/autoapp/frontend/dist

       <Directory /var/www/autoapp/frontend/dist>
           Require all granted
           RewriteEngine On
           RewriteCond %{REQUEST_FILENAME} !-f
           RewriteCond %{REQUEST_FILENAME} !-d
           RewriteCond %{REQUEST_URI} !^/api/
           RewriteRule ^ /index.html [L]
       </Directory>

       ProxyPreserveHost On
       ProxyPass        /api/ http://127.0.0.1:5000/api/
       ProxyPassReverse /api/ http://127.0.0.1:5000/api/
       LimitRequestBody 20971520
   </VirtualHost>
   ```
   HTTPS: `sudo certbot --apache -d autoapp.example.cz`.

4. **Zálohy databáze** (např. denně cronem):
   ```bash
   pg_dump "$DATABASE_URL" | gzip > /var/backups/autoapp-$(date +%F).sql.gz
   ```

5. `.env` na serveru nastav jen pro uživatele služby: `chmod 600 backend/.env`.

**Aktualizace na serveru:** stáhnout novou verzi, v backendu `npm install` a `npx prisma migrate deploy`, ve frontendu znovu `npm run build`, nakonec `sudo systemctl restart autoapp`.

</details>

## Známá omezení a plány

- [ ] Tlačítko pro smazání auta v rozhraní (backend už smazání podporuje).
- [ ] Rozdílná práva pro roli servis (dnes smí záznamy upravovat stejně jako spolumajitel).
- [ ] Administrátorský panel pro hlášení chyb a recenze.
- [ ] Filtrování v knize údržby podle období a typu záznamu.
- [ ] Více automatických testů (API, frontend).
- [ ] Push notifikace a instalace jako PWA.

## Autor

**Antonín Kulakovský** – maturitní práce, SPŠ Vlašim, 2027.
