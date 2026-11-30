# Monitoring Homelab — Prometheus + Grafana + Loki + Fluent Bit

> 🇫🇷 [Français](#français) | 🇬🇧 [English](#english)

---

## Français

### Présentation

Environnement d’observabilité local déployé avec Docker Compose. Les métriques convergent vers Prometheus et les logs vers Loki, puis Grafana interroge les deux sources.  
Objectif : comprendre les fondamentaux de l'observabilité — collecte de métriques, collecte de logs, visualisation et alerting.

### Stack technique

| Composant | Rôle |
|---|---|
| **Prometheus** | Collecte et stockage des métriques |
| **Node Exporter** | Exposition des métriques système Linux (conteneur) |
| **windows_exporter** | Exposition des métriques système Windows (hôte réel) |
| **Grafana** | Visualisation des métriques, logs et gestion des alertes |
| **Loki** | Stockage et requêtage des logs |
| **Fluent Bit** | Collecte et envoi des logs vers Loki |

### Architecture

```
windows_exporter (hôte) ─────────────────────────┐
node_exporter (conteneur) ──→ Prometheus ──→ Grafana
Fluent Bit ──→ Loki ─────────────────────────────┘
```

### Ce que fait ce projet

- Collecte en temps réel des métriques système Windows via windows_exporter
- Stockage et requêtage des métriques avec Prometheus (PromQL)
- Collecte et envoi de logs vers Loki via Fluent Bit
- Visualisation métriques + logs dans Grafana
- Règle d'alerte CPU : déclenchement si utilisation > 80% pendant 1 minute

### Prérequis

- Docker Desktop
- Docker Compose v2+
- windows_exporter installé sur l'hôte (port 9182)

### Lancement

```bash
git clone https://github.com/Arzgui/-monitoring-homelab
cd ./-monitoring-homelab
docker compose up -d
```

Accès :
- Grafana : http://localhost:3000 (admin / admin)
- Prometheus : http://localhost:9090
- Loki : http://localhost:3100

### Ce que j'ai appris

- Fonctionnement d'un stack observabilité complet métriques + logs
- Différence entre métriques (Prometheus/Grafana) et logs (Fluent Bit/Loki)
- Écriture de requêtes PromQL pour calculer l'utilisation CPU Windows
- Configuration de datasources Prometheus et Loki dans Grafana
- Mise en place d'une règle d'alerte avec contact point
- Différence entre node_exporter (Linux) et windows_exporter (Windows)

### Contexte

Ce projet fait suite à mon stage chez Natsu S.A.S où j'ai utilisé Fluent Bit et OpenSearch pour détecter des anomalies sur des événements Windows. J'ai voulu compléter ma vision de l'observabilité en explorant la couche métriques avec Prometheus/Grafana et la couche logs avec Loki.

---

## Simulation d'incident / Incident simulation

### 🇫🇷 Français

**Contexte**  
Pour valider le stack de monitoring, j'ai simulé une montée en charge CPU et observé la détection en temps réel.

**Ce que j'ai fait**
- Lancé un stress test CPU via PowerShell (4 workers en boucle infinie)
- Observé la montée du CPU de ~5% à ~90% sur le dashboard Grafana
- Vérifié le déclenchement de la règle d'alerte (seuil > 80%)
- Stoppé le stress test et observé le retour à la normale

**Ce que j'ai appris**
- Différence entre métriques Linux (node_exporter) et Windows (windows_exporter)
- node_exporter dans Docker monitore le conteneur Linux, pas la machine Windows hôte
- windows_exporter installé sur l'hôte + host.docker.internal permet de monitorer la vraie machine Windows
- La requête PromQL `100 - (avg by(instance) (rate(windows_cpu_time_total{mode="idle"}[5m])) * 100)` calcule correctement l'utilisation CPU Windows

### Screenshots

**Pic CPU Windows (windows_exporter) — montée à ~90%**
![Incident CPU Windows](screenshots/incident-windows.png)

**Comparaison node_exporter (conteneur Linux) — valeurs entre 0.5 et 0.63**
![Incident node exporter](screenshots/incident-node.png)

---

### 🇬🇧 English

### Overview

A complete observability stack deployed locally via Docker Compose.  
Goal: understand observability fundamentals — metrics collection, log collection, visualization, and alerting.

### Tech Stack

| Component | Role |
|---|---|
| **Prometheus** | Metrics collection and storage |
| **Node Exporter** | Linux container metrics exposure |
| **windows_exporter** | Real Windows host metrics exposure |
| **Grafana** | Metrics, logs visualization and alert management |
| **Loki** | Log storage and querying |
| **Fluent Bit** | Log collection and forwarding to Loki |

### Architecture

```
windows_exporter (host) ──────────────────────────┐
node_exporter (container) ──→ Prometheus ──→ Grafana
Fluent Bit ──→ Loki ──────────────────────────────┘
```

### What this project does

- Real-time Windows system metrics collection via windows_exporter
- Metrics storage and querying with Prometheus (PromQL)
- Log collection and forwarding to Loki via Fluent Bit
- Unified metrics + logs visualization in Grafana
- CPU alert rule: triggers if usage > 80% for 1 minute

### Prerequisites

- Docker Desktop
- Docker Compose v2+
- windows_exporter installed on host (port 9182)

### Getting started

```bash
git clone https://github.com/Arzgui/-monitoring-homelab
cd ./-monitoring-homelab
docker compose up -d
```

Access:
- Grafana: http://localhost:3000 (admin / admin)
- Prometheus: http://localhost:9090
- Loki: http://localhost:3100

### What I learned

- How a complete observability stack works (metrics + logs)
- Difference between metrics (Prometheus/Grafana) and logs (Fluent Bit/Loki)
- Writing PromQL queries to compute Windows CPU usage
- Configuring Prometheus and Loki datasources in Grafana
- Setting up an alert rule with a contact point
- Difference between node_exporter (Linux) and windows_exporter (Windows)

### Context

This project follows my internship at Natsu S.A.S where I used Fluent Bit and OpenSearch to detect anomalies in Windows events. I wanted to extend my observability knowledge by exploring the metrics layer with Prometheus/Grafana and the logs layer with Loki.

### Incident Simulation

**Context**  
To validate the monitoring stack, I simulated a CPU spike and observed real-time detection.

**What I did**
- Ran a CPU stress test via PowerShell (4 infinite loop workers)
- Observed CPU rise from ~5% to ~90% on the Grafana dashboard
- Verified alert rule triggered correctly (threshold > 80%)
- Stopped the stress test and observed recovery

**What I learned**
- Difference between Linux metrics (node_exporter) and Windows (windows_exporter)
- node_exporter running in Docker monitors the Linux container, not the Windows host
- windows_exporter on the host + host.docker.internal enables real Windows monitoring
- PromQL query correctly computes Windows CPU usage

### Screenshots

**Windows CPU spike (windows_exporter) — up to ~90%**
![Incident CPU Windows](screenshots/incident-windows.png)

**node_exporter comparison (Linux container) — values between 0.5 and 0.63**
![Incident node exporter](screenshots/incident-node.png)
