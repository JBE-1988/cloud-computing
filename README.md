# Storingsmelder

Een klein meldingensysteem voor storingen. Je meldt een storing via een
formulier, je ziet de openstaande meldingen in een lijst, en je sluit ze af als
ze opgelost zijn.

Deze applicatie is het startpunt voor **Cloud computing (B-UCLL-MGN13A)**. Ze
draait op een Kubernetes-cluster, samen met een PostgreSQL-database. Het image
staat publiek op `ghcr.io/jbe-1988/storingsmelder`.

---

## Wat er in deze repo zit

```
app.py                  de applicatie
requirements.txt        de pakketten die ze nodig heeft
templates/              de HTML van de webpagina
Dockerfile              bouwt het image
k8s/                    de manifests voor Kubernetes
  deployment.yaml         Deployment van de applicatie (2 replicas, image 1.1)
  service.yaml            Service storingsmelder (poort 80 -> 8000)
  db-deployment.yaml      Deployment van PostgreSQL (1 replica, postgres:16-alpine)
  db-service.yaml         Service db (poort 5432), de host in DATABASE_URL
compose.yml             oude opzet met Docker Compose (week 3), niet meer nodig
```

---

## Opzetten op een Kubernetes-cluster

### Wat je nodig hebt

- Een draaiende Kubernetes-cluster, bijvoorbeeld die van Docker Desktop
- `kubectl`, met de juiste context:

```bash
kubectl config current-context   # bv. docker-desktop
kubectl get nodes                # minstens een node met status Ready
```

Je hoeft niets zelf te bouwen of in te loggen: de cluster haalt het image
publiek op van ghcr.io.

### 1. Repo klonen

```bash
git clone https://github.com/JBE-1988/cloud-computing.git
cd cloud-computing
```

### 2. Je Secret aanmaken

Het wachtwoord van de database staat niet in Git. Maak eerst je eigen
`k8s/secret.yaml` op basis van het voorbeeld:

```bash
cp k8s/secret.yaml.example k8s/secret.yaml
```

Vul in `k8s/secret.yaml` bij `POSTGRES_PASSWORD` een wachtwoord in (alleen
letters en cijfers). Dit bestand staat in `.gitignore` en gaat nooit mee in Git.

### 3. Alles opzetten in een lege namespace

```bash
kubectl create namespace proef
kubectl apply -f k8s/ -n proef
```

Dat maakt twee Deployments (`storingsmelder` en `db`) en twee Services
(`storingsmelder` en `db`).

### 4. Wachten tot alles draait

```bash
kubectl get pods -n proef
kubectl rollout status deployment/db -n proef
kubectl rollout status deployment/storingsmelder -n proef
```

Je ziet drie Pods op `Running`: een voor de database en twee voor de
applicatie.

> De applicatie-Pods kunnen de eerste halve minuut een of twee keer herstarten
> (`CrashLoopBackOff`). Dat is normaal: de database is dan nog niet klaar.
> Kubernetes blijft herstarten tot ze verbinding krijgen.

Controleer dat de Services hun Pods gevonden hebben:

```bash
kubectl get endpoints -n proef
```

Bij `storingsmelder` horen twee adressen te staan, bij `db` een.

### 5. Openen in je browser

De Services zijn van het type ClusterIP, dus alleen bereikbaar binnen de
cluster. Leg tijdelijk een lijntje van je laptop naar de Service:

```bash
kubectl port-forward service/storingsmelder 8000:80 -n proef
```

Open http://localhost:8000. Controleer in een tweede venster met welke opslag
de applicatie werkt:

```bash
curl http://localhost:8000/health
```

Daar hoort `"opslag": "PostgreSQL"` te staan.

### Opruimen

```bash
kubectl delete namespace proef
```

### Hoe de applicatie haar database vindt

De applicatie krijgt de environment variable `DATABASE_URL`:

```
postgresql://storing:<wachtwoord>@db:5432/storingen
```

Die wordt in `k8s/deployment.yaml` opgebouwd uit losse stukken: gebruiker,
host en database komen uit de ConfigMap `app-config`, het wachtwoord uit het
Secret `app-secret`.

> **Let op:** de database heeft nog geen blijvende opslag. Verwijder je de
> database-Pod, dan zijn de meldingen weg.

---

## Wat de applicatie nodig heeft

| | |
|---|---|
| Python | 3.11 of hoger |
| Pakketten | staan in `requirements.txt` |
| Poort | 8000, tenzij je `PORT` anders instelt |

## Instellingen

Alles wordt geregeld met environment variables. Er staat niets vast in de code,
en er is geen configuratiebestand dat je moet aanpassen.

| Variabele | Standaard | Wat het doet |
|---|---|---|
| `DATABASE_URL` | leeg | Leeg betekent opslaan in een SQLite-bestand. Vul je hier een PostgreSQL-adres in, dan gebruikt de applicatie die database |
| `SQLITE_PAD` | `/data/storingen.db` | Waar het SQLite-bestand komt te staan |
| `APP_TITEL` | `Storingsmelder op Kubernetes` | De titel bovenaan de pagina |
| `PORT` | `8000` | De poort waarop de applicatie luistert |

Je hoeft de tabel niet zelf aan te maken. De applicatie doet dat bij het
opstarten als ze nog niet bestaat.

## Controleren of ze draait

```
GET /health
```

Draait alles, dan krijg je `{"status": "ok", ...}` met code 200. Kan de
applicatie haar database niet bereiken, dan krijg je code 503.

---

## Een nieuwe versie uitbrengen

```bash
docker build -t ghcr.io/jbe-1988/storingsmelder:<versie> .
docker push ghcr.io/jbe-1988/storingsmelder:<versie>
```

Zet daarna het nieuwe versienummer in `k8s/deployment.yaml` (nooit `latest`) en
pas het toe:

```bash
kubectl apply -f k8s/deployment.yaml
kubectl rollout status deployment/storingsmelder
```
