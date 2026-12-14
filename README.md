<div align="center">

# Mounim Khodji

### Cybersécurité · SOC · Pentest · Développement Django / Python

**Étudiant ingénieur en informatique et réseaux — option Cybersécurité & Réseaux — EMSI, Casablanca**

[![GitHub](https://img.shields.io/badge/GitHub-abdelkhodji--byte-181717?logo=github&logoColor=white)](https://github.com/abdelkhodji-byte)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-5.2-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Nmap](https://img.shields.io/badge/Nmap-Pentest-0B6E4F?logo=nmap&logoColor=white)](https://nmap.org/)
[![Chart.js](https://img.shields.io/badge/Chart.js-4.4-F38B2C?logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)
[![WeasyPrint](https://img.shields.io/badge/PDF-WeasyPrint-FF7F50)](https://weasyprint.org/)

</div>

---

## À propos

Je conçois des applications web de **supervision de sécurité** et d'**automatisation des tests d'intrusion**. Mes projets couvrent le cycle complet d'un événement de sécurité : collecte et analyse des journaux, détection par règles, gestion des alertes et incidents, scans réseau, génération de rapports et assistance par intelligence artificielle.

Deux projets académiques majeurs sont présentés ci-dessous :

1. **SOC Platform** — plateforme de supervision et de traitement des incidents, réalisée en stage chez UTMS.
2. **CyberScan** — plateforme de pentest et d'analyse de vulnérabilités intégrant Nmap et un assistant IA.

## Compétences mises en pratique

- Architecture Django MVT / DRF et organisation modulaire
- Modélisation de données avec l'ORM Django
- Détection d'intrusions par règles, corrélation temporelle et déduplication
- Workflow opérationnel alerte → incident avec traçabilité
- Scans réseau Nmap, modules avancés et analyse des résultats
- Tableaux de bord KPI avec Chart.js et interfaces SOC en mode sombre
- Génération de rapports PDF/HTML
- Authentification, CSRF, validation des formulaires et contrôle d'accès
- Intégration d'assistants IA pour l'interprétation des résultats
- Tests fonctionnels et documentation technique

---

## Projet principal — SOC Platform

### Plateforme web de supervision de la sécurité informatique

**Projet de fin d'année — EMSI / UTMS — 2025/2026**

![Tableau de bord SOC Platform](docs/images/dashboard.png)

[**Rapport de projet PDF**](docs/reports/rapport_soc_platform.pdf)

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

| Règle | Scénario | Condition |
|---|---|---|
| `RULE-001` | SSH Brute Force | ≥ 5 échecs SSH depuis la même IP en 10 minutes |
| `RULE-002` | Credential Stuffing | > 10 échecs de connexion depuis la même IP |
| `RULE-003` | Port Scan | ≥ 5 tentatives de scan depuis la même IP en 5 minutes |
| `RULE-004` | Unauthorized Resource Probing | ≥ 5 réponses HTTP 403 depuis la même IP |
| `RULE-005` | Critical Event | Tout événement de sévérité critique |

Le moteur applique une **fenêtre glissante temporelle** et une **déduplication** pour limiter les alertes redondantes. Une alerte peut être classée faux positif ou escaladée en incident, avec protection contre les doublons.

### Résultats

- **20 tests fonctionnels réalisés**
- **20 tests conformes — 100 %**
- **0 erreur HTTP 500**
- **4 bugs bloquants corrigés**
- **5 bugs mineurs corrigés**
- **9 captures d'écran documentées**

### Stack

`Python 3.12` · `Django 5.2` · `SQLite` · `PostgreSQL (production envisagée)` · `Chart.js 4.4` · `WeasyPrint` · `HTML/CSS/JavaScript` · `Git`

### Galerie SOC Platform

![Authentification SOC](docs/images/login.png)

![Alertes SOC](docs/images/alerts.png)

![Détail d'une alerte SOC](docs/images/alertdetail.png)

![Incidents SOC](docs/images/incident.png)

![Assets supervisés](docs/images/assets.png)

![Import de journaux](docs/images/import.png)

![Simulations d'attaques](docs/images/simul.png)

![Reporting SOC](docs/images/report.png)

---

## Deuxième projet — CyberScan

### Plateforme intelligente de pentest et d'analyse de vulnérabilités

**Projet de fin d'année — EMSI — soutenu le 23 juin 2026**  
**Co-réalisé avec Koaouthar Mohamed — encadrant : M. Zouhair Chiba**

![Dashboard CyberScan](docs/images/cyberscan_dashboard.jpeg)

[**Rapport de projet DOCX**](docs/reports/rapport_pfa_cyberscan.docx) · [**Repository GitHub**](https://github.com/abdelkhodji-byte/network-security-scanner)

CyberScan automatise les opérations de scan réseau et d'analyse de vulnérabilités. La plateforme centralise les résultats dans un tableau de bord interactif, conserve l'historique des scans, génère des rapports détaillés et intègre un assistant IA pour aider à interpréter les findings.

### Objectifs

- Centraliser les tests d'intrusion dans une interface web
- Automatiser les scans Nmap et l'analyse des résultats
- Visualiser les vulnérabilités et les risques via un dashboard
- Générer automatiquement des rapports PDF/HTML
- Accompagner l'utilisateur avec un assistant intelligent
- Fournir un historique des analyses et une gestion des rôles

### Fonctionnalités principales

- Authentification sécurisée et gestion des rôles
- Lancement de scans réseau Nmap avec choix du type de scan et de la cible
- Modules de reconnaissance : découverte d'hôtes, caméras IP, SMB, RDP, bases de données, serveurs web, imprimantes, SSH et Telnet
- Détection d'activité suspecte et alertes IDS
- Analyse des ports, services, versions, CVE et niveaux de risque
- Historique des scans et statistiques
- Génération automatique de rapports PDF/HTML
- Assistant IA pour interpréter les résultats et proposer des recommandations

### Architecture et technologie

![Architecture logicielle CyberScan](docs/images/cyberscan_architecture.png)

![Architecture matérielle CyberScan](docs/images/cyberscan_deployment.png)

**Stack documentée dans le rapport :** Django, Django REST Framework, PostgreSQL, Nmap, Metasploit Framework, Parrot OS, LLM/OpenAI, HTML5, CSS3, JavaScript, Bootstrap, Chart.js et Git.

**Implémentation GitHub associée :** Django, Django REST Framework, SQLite, Nmap, ReportLab et Groq API.

> Les outils de pentest ne doivent être utilisés que sur des systèmes et réseaux possédés ou explicitement autorisés.

### Validation

Les 7 cas de test fonctionnels du rapport sont conformes : connexion, création de compte, scan Nmap, rapport PDF, chatbot IA, historique et déconnexion.

### Perspectives

- Scans planifiés quotidiennement, hebdomadairement ou mensuellement
- Assistant IA avancé avec recommandations de remédiation
- Alertes en temps réel par e-mail et SMS
- Intégration d'OpenVAS, Metasploit et de modèles de machine learning
- Monitoring continu, déploiement cloud et application mobile

### Galerie CyberScan

![Connexion CyberScan](docs/images/cyberscan_login.jpeg)

![Modules de reconnaissance CyberScan](docs/images/cyberscan_recon.jpeg)

![Assistant IA CyberScan](docs/images/cyberscan_ai_assistant.png)

---

## Contact

- GitHub : [@abdelkhodji-byte](https://github.com/abdelkhodji-byte)
- Email : [abdel.khodji@gmail.com](mailto:abdel.khodji@gmail.com)

---

<div align="center">

*Portfolio maintenu avec soin. De nouveaux projets seront ajoutés au fil des réalisations.*

</div>
