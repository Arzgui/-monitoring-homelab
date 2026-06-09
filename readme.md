# Monitoring Homelab — Prometheus + Grafana + Node Exporter

> 🇫🇷 [Français](#français) | 🇬🇧 [English](#english)

---

## Français

### Présentation

Stack de monitoring complet déployé localement via Docker Compose.  
Objectif : comprendre les fondamentaux de l'observabilité — collecte de métriques, visualisation et alerting.

### Stack technique

| Composant | Rôle |
|---|---|
| **Prometheus** | Collecte et stockage des métriques |
| **Node Exporter** | Exposition des métriques système (CPU, RAM, disque, réseau) |
| **Grafana** | Visualisation des métriques et gestion des alertes |

### Ce que fait ce projet

- Collecte en temps réel des métriques système via Node Exporter
- Stockage et requêtage des métriques avec Prometheus (PromQL)
- Visualisation via dashboard Grafana (Node Exporter Full — ID 1860)
- Règle d'alerte CPU : déclenchement si utilisation > 80% pendant 1 minute

### Prérequis

- Docker Desktop
- Docker Compose v2+

### Lancement

```bash
git clone https://github.com/Arzgui/monitoring-homelab
cd monitoring-homelab
docker compose up -d
```

Accès :
- Grafana : http://localhost:3000 (admin / admin)
- Prometheus : http://localhost:9090

### Ce que j'ai appris

- Fonctionnement d'un stack monitoring orienté métriques
- Différence entre métriques (Prometheus/Grafana) et logs (Fluent Bit/OpenSearch)
- Écriture de requêtes PromQL pour calculer l'utilisation CPU
- Configuration d'une datasource et import de dashboard dans Grafana
- Mise en place d'une règle d'alerte avec contact point

### Contexte

Ce projet fait suite à mon stage chez Natsu S.A.S où j'ai utilisé Fluent Bit et OpenSearch pour détecter des anomalies sur des événements Windows. J'ai voulu compléter ma vision du monitoring en explorant la couche métriques avec Prometheus et Grafana.

---

## English

### Overview

A complete monitoring stack deployed locally via Docker Compose.  
Goal: understand observability fundamentals — metrics collection, visualization, and alerting.

### Tech Stack

| Component | Role |
|---|---|
| **Prometheus** | Metrics collection and storage |
| **Node Exporter** | System metrics exposure (CPU, RAM, disk, network) |
| **Grafana** | Metrics visualization and alert management |

### What this project does

- Real-time system metrics collection via Node Exporter
- Metrics storage and querying with Prometheus (PromQL)
- Visualization via Grafana dashboard (Node Exporter Full — ID 1860)
- CPU alert rule: triggers if usage > 80% for 1 minute

### Prerequisites

- Docker Desktop
- Docker Compose v2+

### Getting started

```bash
git clone https://github.com/Arzgui/monitoring-homelab
cd monitoring-homelab
docker compose up -d
```

Access:
- Grafana: http://localhost:3000 (admin / admin)
- Prometheus: http://localhost:9090

### What I learned

- How a metrics-oriented monitoring stack works
- Difference between metrics (Prometheus/Grafana) and logs (Fluent Bit/OpenSearch)
- Writing PromQL queries to compute CPU usage
- Configuring a datasource and importing a dashboard in Grafana
- Setting up an alert rule with a contact point

### Context

This project follows my internship at Natsu S.A.S where I used Fluent Bit and OpenSearch to detect anomalies in Windows events. I wanted to extend my monitoring knowledge by exploring the metrics layer with Prometheus and Grafana.
