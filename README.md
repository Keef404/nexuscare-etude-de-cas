# NexusCare : étude de cas

> Étude de cas d'un projet d'équipe, publiée avec l'accord des coéquipiers. Ce dépôt ne contient aucun code source.

> **English summary.** Case study of a team project: a collaborative medical videoconferencing platform with AI-assisted reporting, developed around the NEXUS AI Innovation Lab for Health. No source code is included here.

## Contexte

Projet de BUT Informatique 3e année, IUT de Créteil-Vitry (UPEC), 2026. Plateforme de téléconsultation et de réunions de concertation en oncologie (OncoCollab), avec génération de comptes rendus assistée par IA.

## Ma contribution (en équipe)

J'ai fortement participé, au sein de l'équipe, aux volets suivants :

- back-end et base de données ;
- interface web ;
- transcription et IA ;
- tests et documentation.

## Stack du projet

NestJS, PostgreSQL, Redis, Express et Socket.IO (WebRTC), React, Vite, Tailwind CSS, FastAPI (Python), Docker.

## Architecture

```
interface web (React)  ->  API REST (NestJS)  ->  PostgreSQL / Redis
        |
serveur temps réel (Socket.IO, WebRTC)
        |
services IA (transcription, génération de rapport)
```

## Crédits

Projet de l'organisation NEXUS AI Innovation Lab for Health et de son équipe. Contributeurs visibles dans l'historique git : EnproGoat, esevin (Eliott Sevin), printf("dric") ; pour le module OncoVision : Super_Crafting, Ismael Ameziane.

## Droits

Le projet appartient à son équipe et à ses porteurs. Aucune licence n'est accordée.

## Contact

Enock KUEVI : enock.kuevi@gmail.com
