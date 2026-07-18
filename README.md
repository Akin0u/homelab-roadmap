# Homelab Roadmap

## Contexte

Ce dépôt documente la mise en œuvre progressive de mon homelab personnel sur un NAS UGREEN avec Docker.

L’objectif est de structurer, sécuriser et documenter un environnement auto-hébergé orienté multimédia, accès distant privé, reverse proxy et services open source réutilisables.

Ce projet sert à la fois de laboratoire technique personnel et de vitrine publique pour démontrer ma méthode de travail, mes choix d’architecture et ma capacité à documenter un environnement d’infrastructure.

## Objectifs

- Revoir la configuration de Jellyfin.
- Préparer une exposition maîtrisée via reverse proxy.
- Restreindre l’accès à certains services à un cercle familial limité.
- Conserver une base d’accès privée via Tailscale.
- Sécuriser les services internes comme Homarr et Bentopdf.
- Déployer Traefik, Traefik Manager et AdGuard Home.
- Construire une base réutilisable pour un futur projet de NAS open source prêt à l’emploi.

## État actuel

### Infrastructure
- NAS UGREEN utilisé comme hôte principal.
- Services déployés en Docker.
- Tailscale déjà configuré sur plusieurs machines du foyer.

### Services déjà en place
- Jellyfin
- Homarr
- Bentopdf
- Tailscale

### Services prévus
- Traefik
- Traefik Manager
- AdGuard Home

## Accès et sécurité

### Accès actuel
- Accès local au réseau domestique.
- Accès distant privé via Tailscale.

### Principes retenus
- Limiter l’exposition Internet au strict nécessaire.
- Garder les interfaces d’administration en local ou via Tailscale.
- Utiliser un reverse proxy centralisé seulement pour les services qui en ont réellement besoin.
- Préparer une séparation claire entre services privés, familiaux et potentiellement publics.

## Dépôt en construction

Ce dépôt évolue au fil d’une roadmap sur 30 jours.

Les prochaines étapes sont :
- documenter l’architecture existante ;
- inventorier les conteneurs, ports et volumes ;
- définir la cible réseau et sécurité ;
- préparer les stacks Docker documentées ;
- publier des notes techniques réutilisables sur GitHub.

## Arborescence prévue

```text
docs/
inventory.md
network-access.md
security-notes.md
screenshots/
```

## Auteur

Projet maintenu par Akin CEYLAN.

## Statut

Travail en cours.
