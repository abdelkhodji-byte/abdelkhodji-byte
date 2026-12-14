<div align="center">

# Mounim Khodji

### Cybersécurité · SOC · Développement Django / Python

**Étudiant ingénieur en informatique et réseaux — option Cybersécurité & Réseaux — EMSI, Casablanca**

[![GitHub](https://img.shields.io/badge/GitHub-abdelkhodji--byte-181717?logo=github&logoColor=white)](https://github.com/abdelkhodji-byte)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-5.2-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Chart.js](https://img.shields.io/badge/Chart.js-4.4-F38B2C?logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)
[![WeasyPrint](https://img.shields.io/badge/PDF-WeasyPrint-FF7F50)](https://weasyprint.org/)

</div>

---

## À propos

Je conçois des applications web de **supervision de sécurité** qui couvrent tout le cycle de vie d'un événement : ingestion des journaux, détection par règles, gestion des alertes, traitement des incidents, simulation d'attaques et reporting.

Mon projet de fin d'année, réalisé au sein de **UTMS**, a donné lieu à une plateforme SOC complète développée avec **Django**, validée par **20 tests fonctionnels conformes à 100 %** et documentée par 9 captures d'écran.

## Compétences mises en pratique

- Architecture Django MVT et organisation modulaire en applications spécialisées
- Modélisation de données avec l'ORM Django
- Détection d'intrusions par règles et corrélation temporelle
- Algorithme de fenêtre glissante et déduplication des alertes
- Workflow opérationnel alerte → incident avec traçabilité
- Tableaux de bord KPI avec Chart.js et interface SOC en mode sombre
- Génération de rapports PDF/HTML avec WeasyPrint
- Sécurisation Django : authentification, CSRF, validation des formulaires et contrôle d'accès
- Tests fonctionnels et documentation technique

---

## Projet principal — SOC Platform

### Plateforme web de supervision de la sécurité informatique

**Projet de fin d'année — EMSI / UTMS — 2025/2026**

![Tableau de bord SOC Platform](docs/images/dashboard.png)

[**Rapport de projet PDF**](docs/reports/rapport_soc_platform.pdf) · [**Rapport de soutenance**](https://github.com/abdelkhodji-byte/abdelkhodji-byte/tree/main/docs/reports)

SOC Platform est une plateforme Django destinée aux équipes opérationnelles chargées de surveiller, détecter et traiter les incidents de sécurité. Elle suit un événement depuis son import jusqu'à sa transformation éventuelle en incident, avec conservation des preuves et des actions d'investigation.

### Modules développés

| Module | Responsabilité |
|---|---|
| `accounts` | Authentification, déconnexion et sessions |
| `assets` | Inventaire et CRUD des équipements supervisés |
| `logs` | Import, parsing et consultation des événements |
| `detection` | Règles, fenêtre glissante, corrélation et déduplication |
| `alerts` | Alertes, statuts, preuves et escalade |
| `incidents` | Investigation, notes horodatées, statuts et clôture |
| `simulations` | Scénarios d'attaques synthétiques pour valider la détection |
| `reports` | KPI consolidés et export PDF/HTML |
| `dashboard` | Vue synthétique avec graphiques et indicateurs |

### Moteur de détection

Cinq règles couvrent les scénarios les plus fréquents :

| Règle | Scénario | Condition |
|---|---|---|
| `RULE-001` | SSH Brute Force | ≥ 5 échecs SSH depuis la même IP en 10 minutes |
| `RULE-002` | Credential Stuffing | > 10 échecs de connexion depuis la même IP |
| `RULE-003` | Port Scan | ≥ 5 tentatives de scan depuis la même IP en 5 minutes |
| `RULE-004` | Unauthorized Resource Probing | ≥ 5 réponses HTTP 403 depuis la même IP |
| `RULE-005` | Critical Event | Tout événement de sévérité critique |

Le moteur applique une **fenêtre glissante temporelle** et une **déduplication** pour limiter les alertes redondantes. Une alerte peut être classée faux positif ou escaladée en incident, avec protection contre les doublons.

### Résultats de validation

- **20 tests fonctionnels réalisés**
- **20 tests conformes — 100 %**
- **0 erreur HTTP 500**
- **4 bugs bloquants corrigés**
- **5 bugs mineurs corrigés**
- **9 captures d'écran documentées**

### Stack

`Python 3.12` · `Django 5.2` · `SQLite` · `PostgreSQL (production envisagée)` · `Chart.js 4.4` · `WeasyPrint` · `HTML/CSS/JavaScript` · `Git` · `VS Code`

### Améliorations futures

- Agents de collecte temps réel : syslog, agents réseau
- Corrélation multi-sources de type SIEM
- Authentification multi-facteurs
- Migration vers une architecture microservices
- Enrichissement des règles avec IOC et threat intelligence

---

## Galerie — SOC Platform

### Authentification

![Connexion SOC Platform](docs/images/login.png)

### Tableau de bord

![KPI et graphiques](docs/images/dashboard.png)

*KPI, tendance des alertes, incidents ouverts, assets supervisés, règles actives et types d'événements.*

### Alertes

![Liste des alertes](docs/images/alerts.png)

*Filtrage par sévérité et statut, type d'alerte, IP source et état d'investigation.*

![Détail d'une alerte](docs/images/alertdetail.png)

*Preuves corrélées, règle déclenchée, sévérité, adresse IP et actions de traitement.*

### Incidents

![Gestion des incidents](docs/images/incident.png)

*Workflow d'investigation, sévérité, statut et suivi des incidents.*

### Assets supervisés

![Inventaire des assets](docs/images/assets.png)

*Équipements supervisés, adresses IP, systèmes d'exploitation, types et statuts.*

### Import de journaux

![Import de journaux](docs/images/import.png)

*Import de fichiers de logs structurés et Normalisation des événements.*

### Simulations d'attaques

![Simulations d'attaques](docs/images/simul.png)

*Scénarios SSH Brute Force, Port Scan, Critical Event, Resource Probing, historique et alertes générées.*

### Reporting

![Génération de rapport](docs/images/report.png)

*KPI, répartition des alertes, incidents et export PDF.*

---

## Projet secondaire — Network Security Scanner

### Plateforme Django/DRF de reconnaissance réseau modulaire

[**Voir le repository GitHub**](https://github.com/abdelkhodji-byte/network-security-scanner)

![Modules de reconnaissance](docs/images/recon_modules.png)

Plateforme de scans réseau autorisés avec validation IPv4/CIDR, modules modulaires Nmap/WhatWeb/Nuclei, historique des scans, alertes de risque, rapports PDF/HTML et chatbot d'assistance à la sécurité.

**Stack :** Python, Django 5, Django REST Framework, SQLite, Nmap, WhatWeb, Nuclei, ReportLab, Chart.js et Groq API.

---

## Contact

- GitHub : [@abdelkhodji-byte](https://github.com/abdelkhodji-byte)
- LinkedIn : `[à compléter]`
- Email : `[à compléter]`

---

<div align="center">

*Portfolio maintenu avec soin. De nouveaux projets seront ajoutés au fil des réalisations.*

</div>
