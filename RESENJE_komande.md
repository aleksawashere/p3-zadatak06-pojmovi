# Zvanični zadatak 2 – rešenje, komande redom

Username u primeru je `pg20220043`, zamenite ga svojim (i u `compose.yaml` i u `env/backend.env`). Sve se kuca iz foldera `zadatak2`.

**Zahtev 1** – `backend/Dockerfile` (gotov je u ovom folderu).

**Zahtevi 2 i 3** – image i probni kontejner
```bash
docker build -t pg20220043-backend ./backend
docker run -d --name pg20220043-provera -p 3001:3000 pg20220043-backend
curl localhost:3001/health
```

**Zahtev 4** – dokazni fajl
```bash
echo "BACKEND IMAGE" > pg20220043-backend.txt
docker images pg20220043-backend >> pg20220043-backend.txt
echo "BACKEND CONTAINER" >> pg20220043-backend.txt
docker ps --filter name=pg20220043-provera >> pg20220043-backend.txt
echo "BACKEND LOGS" >> pg20220043-backend.txt
docker logs pg20220043-provera >> pg20220043-backend.txt 2>&1
echo "BACKEND HEALTH" >> pg20220043-backend.txt
curl -s localhost:3001/health >> pg20220043-backend.txt
```

**Zahtevi 5–8** – `compose.yaml` i `env/backend.env` (gotovi su u ovom folderu).

**Zahtevi 9 i 10** – pokretanje, igra i ocena
```bash
docker compose up -d --build
curl localhost:4000/health
# u browser-u odigrajte igru do kraja: localhost:5000
chmod +x checkit-g4.sh
sudo ./checkit-g4.sh pg20220043
```

**Na kraju**
```bash
docker compose down -v
docker rm -f pg20220043-provera
```
