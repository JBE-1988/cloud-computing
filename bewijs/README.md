# Bewijs

Screenshots van wat je niet uit de code kan aflezen. Cluster: kind (`kind-cloud`) op Ubuntu,
Traefik geinstalleerd met Helm, applicatie op `http://storingen.localhost`.

## Data overleeft het verwijderen van de Pod (PersistentVolumeClaim)

| Bestand | Wat je ziet |
|---|---|
| `02-meldingen-voor-verwijderen-db-pod.png` | Twee meldingen, opgeslagen in PostgreSQL, via `storingen.localhost` |
| `01-data-overleeft-verwijderen-db-pod.txt` | De uitvoer: PVC `db-data` is `Bound`, de db-Pod wordt verwijderd, de Deployment maakt een nieuwe (andere naam, AGE 9s), `/health` geeft `PostgreSQL`, nog altijd `2 open melding(en)` |
| `03-meldingen-na-verwijderen-db-pod.png` | Dezelfde twee meldingen, na de nieuwe db-Pod |
| `04-week6-pvc-bound-en-db-pod-verwijderd.png` | Dezelfde test in week 6: `kubectl get pvc` / `get pv` (Bound, reclaim policy Delete) en `kubectl delete pod db-...` |

## Ingress: de applicatie werkt op een hostnaam

| Bestand | Wat je ziet |
|---|---|
| `05-traefik-ingressclass-en-ingress.png` | Traefik-Pod `Running`, Service `traefik` (NodePorts 30080/30443; `EXTERNAL-IP <pending>` omdat kind op Linux geen LoadBalancer heeft), IngressClass `traefik (default)`, Ingress `storingsmelder` op `storingen.localhost` |
| `06-twee-backends-een-hostnaam-whoami-pad.png` | Routeren op pad (labo 7, stap 5): `storingen.localhost/whoami` gaat naar whoami, `X-Forwarded-Server` is de Traefik-Pod. Dat pad is daarna weer uit de Ingress gehaald |

Geen enkele screenshot bevat een wachtwoord.
