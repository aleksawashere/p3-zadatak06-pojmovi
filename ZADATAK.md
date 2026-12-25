# Zvanični zadatak 2 – Docker (spajanje pojmova)

**Ukupno:** 10 zahteva × 1 poen u skripti (na testu Docker nosi 5 poena) · **Skripta:** `checkit-g4.sh` · **Vreme za vežbu:** 15–20 minuta

## Opis aplikacije

Ovo je zadatak koji su profesori objavili za vežbanje. Aplikacija je igra u kojoj se Docker pojmovi spajaju sa objašnjenjima. Aplikacija ima tri dela: Express backend (`backend/`), React + Vite frontend (`frontend/`) i PostgreSQL bazu, čija je tabela u `db/init.sql`. Kod je gotov, a vi treba da celu aplikaciju pokrenete u Docker-u. Zahtevi ispod sastavljeni su prema onome što njihova skripta proverava.

## Projekat

- Klonirajte repozitorijum i napravite svoju granu `<username>-resenje`. Sve komande se pokreću iz foldera projekta.
- Fajl `backend/Dockerfile` je prazan, da biste ga sami napisali. U zvaničnom repozitorijumu je popunjen.
- Gde piše `<username>`, stavite svoje korisničko ime (dva slova i osam cifara, npr. `pg20220043`).

## Zahtevi

### Zahtev 1 – Dockerfile za backend

Napišite `backend/Dockerfile`. Bazni image je `node:20-slim`, a radni folder `/app`. Prvo se kopira `package.json` i instaliraju paketi, a tek zatim ostatak koda. Navedite port na kom backend radi (nađite ga u `backend/server.js`). Kontejner pokreće npm skriptu `dev`, a komandu napišite u obliku niza.

**Skripta proverava:** da li su u fajlu sve te stavke. Ako jedna fali, zahtev nosi 0.

### Zahtev 2 – image

Od tog Dockerfile-a napravite image sa imenom `<username>-backend`. **Skripta proverava** da li postoji image sa tačno tim imenom.

### Zahtev 3 – probni kontejner

Od tog image-a pokrenite kontejner `<username>-provera`. Radi u pozadini, a na računaru je dostupan na portu **3001**. Ostavite ga da radi do kraja.

**Skripta proverava:** da li kontejner radi i da li `localhost:3001/health` vraća `"status":"running"`. Baza još ne postoji, pa je `"database":"unavailable"` ovde u redu.

### Zahtev 4 – dokazni fajl

Napravite fajl `<username>-backend.txt` sa četiri dela. Svaki počinje naslovom u posebnom redu, a ispod je izlaz komande:

- `BACKEND IMAGE` – podaci o image-u;
- `BACKEND CONTAINER` – podaci o probnom kontejneru;
- `BACKEND LOGS` – njegovi logovi;
- `BACKEND HEALTH` – odgovor sa `/health`.

**Skripta proverava:** da li su tu sva četiri naslova, tačno tako napisana, i da li ispod svakog ima sadržaja.

### Zahtev 5 – compose.yaml

Napišite `compose.yaml` u root-u projekta. Ime projekta je `<username>-projekat`, a servisi su `backend`, `frontend` i `database`.

**Skripta proverava:** da li je fajl ispravan, da li se projekat tako zove i da li postoje sva tri servisa.

### Zahtev 6 – image, imena i env fajlovi

- Backend koristi image koji ste već napravili, dakle bez `build`. Frontend se pravi iz foldera `frontend`, a baza je `postgres:17`.
- Kontejneri se zovu `<username>-server` (backend), `<username>-app` (frontend) i `<username>-baza`.
- Svaki servis čita svoj fajl iz foldera `env`.
- U `env/backend.env` upišite svoj username i ime kontejnera svoje baze.

**Skripta proverava:** svaku stavku posebno. Ako backend ima i `build`, gubite deo poena.

### Zahtev 7 – portovi, mreža i redosled

- Na računaru je backend na portu **4000**, a frontend na portu **5000**. Portove u kontejnerima nađite u projektu.
- Adresu backend-a koju koristi browser proverite u `env/frontend.env`.
- Sva tri servisa su na mreži sa eksplicitnim imenom `<username>-mreza`.
- Backend se pokreće tek kada je baza **zdrava**, a frontend posle backend-a.

**Skripta proverava:** oba porta, adresu, mrežu i redosled pokretanja, svaku stavku posebno.

### Zahtev 8 – volumeni i provera baze

- Kod backend-a i kod frontend-a mapiraju se u `/app`, a `/app/node_modules` u oba ostaje iz image-a.
- Podaci baze (`/var/lib/postgresql/data`) su u imenovanom volumenu `<username>-postgres-data`.
- `db/init.sql` se mapira u `/docker-entrypoint-initdb.d/init.sql`, samo za čitanje.
- Baza se proverava sa `pg_isready`, za korisnika `student` i bazu `games`: na 10 sekundi, najduže 10 sekundi, 6 pokušaja.

**Skripta proverava:** svaki volumen i svaku vrednost posebno.

### Zahtev 9 – aplikacija radi

Pokrenite celu aplikaciju Docker Compose-om i ostavite je da radi. **Skripta proverava** da li rade sva tri kontejnera, da li se otvara `localhost:5000` i da li `localhost:4000/health` vraća `"database":"available"`. Ako aplikacija ne radi u trenutku provere, **zahtevi 6–9 nose 0**.

### Zahtev 10 – rezultat u bazi

Otvorite `localhost:5000` i spojite sva četiri pojma sa objašnjenjima (prvo kliknite na pojam, pa na objašnjenje). Treba da se pojavi poruka „Rezultat je uspešno sačuvan u bazi.”

**Skripta proverava:** da li u tabeli `game_results` postoji završena igra sa vašim username-om.

## Provera

```bash
chmod +x checkit-g4.sh
sudo ./checkit-g4.sh <username>

# kad završite, ugasite sve (oba zvanična zadatka koriste ista imena)
docker compose down -v
docker rm -f <username>-provera
```
