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
  db-pvc.yaml             PersistentVolumeClaim db-data (1Gi) voor de database
  configmap.yaml          ConfigMap app-config (gebruiker, host, database, titel)
  secret.yaml.example     voorbeeld voor het Secret app-secret (wachtwoord)
  ingress.yaml            Ingress op storingen.localhost, via Traefik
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

- [Helm](https://helm.sh), om de Ingress controller te installeren
  (Windows: `winget install Helm.Helm`)
- **Traefik** als Ingress controller. Zonder controller doet de Ingress niets.
  (Niet ingress-nginx: dat project is sinds maart 2026 met pensioen, zie labo 7.)
  Een keer per cluster installeren:

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm install traefik traefik/traefik --namespace traefik --create-namespace --wait
kubectl get ingressclass         # traefik (default)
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

### 3. Alles opzetten

```bash
kubectl apply -f k8s/
```

Liever in een verse namespace? De manifests bevatten geen vaste namespace:

```bash
kubectl create namespace proef
kubectl apply -f k8s/ -n proef
```

Zet de hostnaam `storingen.localhost` maar in een namespace tegelijk: twee
Ingresses met dezelfde host en hetzelfde pad zitten elkaar in de weg.

Dat maakt een ConfigMap, een Secret, een PersistentVolumeClaim, twee
Deployments (`storingsmelder` en `db`), twee Services (`storingsmelder` en
`db`) en een Ingress (`storingsmelder`).

### 4. Wachten tot alles draait

```bash
kubectl get pods
kubectl rollout status deployment/db
kubectl rollout status deployment/storingsmelder
```

Je ziet drie Pods op `Running`: een voor de database en twee voor de
applicatie.

> De applicatie-Pods kunnen de eerste halve minuut een paar keer herstarten
> (`CrashLoopBackOff`). Dat is normaal: de database is dan nog niet klaar.
> Kubernetes blijft herstarten tot ze verbinding krijgen.

Controleer dat de Services hun Pods en de Ingress zijn Service gevonden hebben:

```bash
kubectl get endpointslices
kubectl describe ingress storingsmelder
```

### 5. Openen in je browser

Hostname: **http://storingen.localhost**

Geen port-forward nodig: Traefik luistert op poort 80 van je laptop en stuurt
verzoeken voor `storingen.localhost` door naar de Service `storingsmelder`.
Je browser weet zelf dat `*.localhost` naar je eigen machine wijst.

Controleren met curl (curl lost `.localhost` niet zelf op, dus geef de host mee):

```bash
curl -H "Host: storingen.localhost" http://localhost/health
```

Daar hoort `"opslag": "PostgreSQL"` te staan.

| Wat je ziet | Betekenis |
|---|---|
| `404 page not found` | Traefik heeft geen bruikbare regel: controleer `ingressClassName`, de naam van de Service en de poort (80, die van de Service) |
| `503 no available server` | De regel klopt, maar er draait nog geen Pod. Even wachten, of kijk met `kubectl get pods` |

### Opruimen

```bash
kubectl delete -f k8s/
```

> **Let op:** dit verwijdert ook de PersistentVolumeClaim, en daarmee de
> meldingen in de database. Traefik blijft staan: die hoort bij de cluster.

### Hoe de applicatie haar database vindt

De applicatie krijgt de environment variable `DATABASE_URL`:

```
postgresql://storing:<wachtwoord>@db:5432/storingen
```

Die wordt in `k8s/deployment.yaml` opgebouwd uit losse stukken: gebruiker,
host en database komen uit de ConfigMap `app-config`, het wachtwoord uit het
Secret `app-secret`.

De data van PostgreSQL staat op de PersistentVolumeClaim `db-data`, gemount op
`/var/lib/postgresql/data`. Verwijder je de database-Pod, dan maakt Kubernetes
een nieuwe en zijn de meldingen er nog.

---

## Bewijs

Wat je niet uit de code kan aflezen, staat als screenshot in de map
[`bewijs/`](bewijs/), met uitleg in [`bewijs/README.md`](bewijs/README.md):
data die het verwijderen van de database-Pod overleeft, Traefik met de Ingress,
en twee backends achter een hostnaam.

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
