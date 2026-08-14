# 🛡️ Sécurisation d'un réseau avec pfSense, Suricata et ELK

Projet académique de mise en place d'un système de défense réseau basé sur **pfSense**, **Suricata** et la stack **ELK** (Elasticsearch, Logstash, Kibana), avec collecte des journaux via **Filebeat**.

## 🎯 Objectif

Concevoir une infrastructure virtuelle permettant de :
- filtrer et contrôler le trafic réseau avec pfSense ;
- détecter des activités suspectes avec Suricata ;
- centraliser les journaux de sécurité ;
- visualiser et analyser les événements dans Kibana ;
- évaluer la détection au moyen de scénarios de sécurité contrôlés.

## 🏗️ Architecture

L'environnement de test repose sur une infrastructure virtuelle comprenant :
- un pare-feu pfSense ;
- une machine Ubuntu d'administration hébergeant la stack ELK ;
- un poste Windows client ;
- une machine Kali Linux utilisée pour les tests de sécurité.

> Les tests doivent être réalisés uniquement dans un environnement autorisé et isolé.

## 🔄 Chaîne de supervision

```text
Trafic réseau
     │
     ▼
  pfSense
     │
     ▼
 Suricata ───► eve.json
                  │
                  ▼
               Filebeat
                  │
                  ▼
               Logstash
                  │
                  ▼
            Elasticsearch
                  │
                  ▼
                Kibana
```

## 🧪 Scénarios évalués

Le projet documente notamment :
- reconnaissance réseau avec Nmap ;
- tentative de brute-force SSH ;
- simulation de trafic de type DoS ;
- observation des alertes générées par Suricata et leur visualisation dans Kibana.

## ⚙️ Configuration

Les configurations et procédures sont organisées dans les dossiers :
- `pfSense/`
- `Suricata/`
- `ELK/`
- `attacks/`

## 📊 Résultats

Les tests ont permis d'observer les alertes de sécurité et leur remontée dans l'environnement de supervision. Les captures d'écran peuvent être placées dans `screenshots/`.

## 📚 Documentation

Le mémoire complet est disponible dans [`docs/Project.pdf`](docs/Project.pdf).

## 🔐 Avertissement

Ce dépôt présente un laboratoire de cybersécurité destiné à l'apprentissage et à l'expérimentation dans un environnement contrôlé. Ne reproduisez pas les scénarios d'attaque contre des systèmes pour lesquels vous n'avez pas d'autorisation.

## 🧰 Technologies

`pfSense` · `Suricata` · `Elasticsearch` · `Logstash` · `Kibana` · `Filebeat` · `Nmap` · `Kali Linux` · `VirtualBox`
