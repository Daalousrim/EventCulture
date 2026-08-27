EventCulture

Plateforme Full-Stack de gestion et de réservation d’événements culturels

EventCulture est une plateforme web complète dédiée à la gestion et à la réservation d’événements culturels tels que les concerts, festivals, expositions et spectacles de théâtre.

Le projet répond à un besoin concret de digitalisation du secteur culturel marocain. Il permet aux utilisateurs de découvrir et réserver des événements, aux organisateurs de gérer leurs événements et aux administrateurs de superviser la plateforme.

Technologies utilisées

Frontend

* React.js
* Vite
* Context API
* JavaScript
* HTML5
* CSS3
* Chart.js
* Leaflet

Backend

* Laravel
* PHP
* REST API
* Laravel Sanctum
* Eloquent ORM

Base de données

* MySQL
* Relations avec clés étrangères
* Soft Deletes
* Procédures stockées
* Triggers d’audit

Fonctionnalités

* Authentification et gestion des rôles :
    * Utilisateur
    * Organisateur
    * Administrateur
* Gestion des événements culturels
* Réservation en ligne
* Génération de tickets PDF
* Envoi d’e-mails via SMTP Gmail
* Dashboards analytiques avec Chart.js
* Carte interactive avec Leaflet
* Import et export XML
* Support multilingue : français et anglais
* Gestion des suppressions avec Soft Deletes

Architecture

Le projet est basé sur une architecture séparant le frontend, le backend et la base de données.

EventCulture
│
├── Frontend
│   └── React + Vite
│
├── Backend
│   └── Laravel REST API
│
└── Database
    └── MySQL

Le frontend React communique avec l’API REST Laravel afin de gérer l’authentification, les événements, les réservations et les différentes fonctionnalités de la plateforme.

Objectifs du projet

* Faciliter la découverte des événements culturels.
* Simplifier la réservation en ligne.
* Permettre aux organisateurs de gérer leurs événements.
* Fournir aux administrateurs des outils de supervision et d’analyse.
* Contribuer à la digitalisation du secteur culturel marocain.

Projet de fin d’étude

Projet réalisé dans le cadre de ma formation en Développement Digital — OFPPT.

Auteur

Rim Daalous

GitHub : Daalousrim

## Aperçu du projet

### Page d'accueil
![Homepage](homepage.png)

### Événements
![Détails de l'événement](event_detail.png)

### Dashboard Administrateur
![Dashboard Admin](dashboard_admin.png)

### Ticket PDF
![Ticket PDF](ticket_pdf.png)

### Confirmation par email
![Confirmation Email](confirmation_email.png)
