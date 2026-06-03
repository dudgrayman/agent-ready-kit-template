# Agent Ready Kit Template

Template statique pour rendre un petit site plus lisible par les agents IA, crawlers, moteurs de recherche et outils d’extraction.

Ce kit n’est pas un outil SEO magique.  
Il ne garantit pas qu’un site sera recommandé par ChatGPT, Google AI, Perplexity ou un moteur de recherche.

L’objectif est plus simple :

- exposer des fichiers publics lisibles par les agents ;
- aider les crawlers à comprendre le rôle d’un petit site ;
- séparer le sitemap Google des fichiers destinés aux agents ;
- fournir des données structurées simples ;
- préparer une future interaction agent/site via un fichier de contact structuré.

## Fichiers inclus

- `llms.txt` — point d’entrée court pour agents IA
- `llms-full.txt` — résumé plus complet du site
- `agent.md` — profil du site pour agents
- `site-profile.json` — données structurées globales
- `pages.json` — liste des pages importantes
- `articles.json` — liste structurée des articles ou contenus longs
- `contact-intent.json` — structure de demande de contact préparée par agent
- `sitemap-google.xml` — sitemap propre pour Google et moteurs classiques
- `schema-jsonld.html` — exemple de données structurées JSON-LD
- `README-installation.md` — notes d’installation

## Philosophie

Les petits sites ne devraient pas être lisibles uniquement par les humains.

Ils peuvent aussi exposer des fichiers simples, publics et structurés pour aider les assistants IA, les crawlers et les futurs agents autonomes à comprendre :

- qui est derrière le site ;
- quelles pages sont importantes ;
- quels projets existent ;
- comment contacter le propriétaire ;
- quelles données peuvent être extraites proprement.

## Exemple réel

Ce template est inspiré de la couche Agent Ready utilisée sur DudApps :

https://dudapps.ch/agent-ready.html
