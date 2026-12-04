# TCHOUONLA Fanoelle

**Étudiante & développeuse full-stack** — Cameroun

Je développe des applications métier — web, mobile et **modules Odoo** — pour
des contextes où l'infrastructure ne suit pas toujours : réseau intermittent,
téléphones d'entrée de gamme, utilisateurs pressés. Cette contrainte oriente la
plupart de mes choix techniques — architectures hors ligne d'abord,
synchronisation différée, interfaces qui vont à l'essentiel.

**Socle solide en développement Odoo** (versions 15 et 17) : modèles et
héritage, champs calculés, contraintes, vues et assistants, rapports QWeb,
tâches planifiées, sécurité par groupes.

---

## Ce sur quoi je travaille

### 🏪 Boutique CRM
*Plateforme de fidélisation clientèle pour commerces de détail*

Un commerçant encaisse ses ventes sur son téléphone, constitue son fichier
clients au fil des passages, et relance par SMS ceux qui s'éloignent. Toute
l'application fonctionne **sans connexion** : les données sont écrites en
SQLite locale, la synchronisation rattrape le retard quand le réseau revient.

Segmentation RFM automatique, détection de doublons, recherche tolérante aux
fautes de frappe, gestion des rôles vendeur/gérant.

`Flutter` · `NestJS` · `PostgreSQL` · `SQLite`

### 🚕 Sécurité Taxi Cameroun
*Sécurité des transports en commun*

Un passager scanne le code QR collé dans un taxi et sait, **avant de monter**,
qui conduit et si ses papiers ont été contrôlés. Une fois à bord, il partage
son trajet avec un proche et peut déclencher une alerte d'un seul appui.

*Dépôt privé — démonstration sur demande*

### 🤝 Mutuelle — module Odoo 17
*Deux mutuelles d'entreprise, fonds séparés*

Deux mutuelles dans une seule application — celle du personnel, celle des
cadres — dont les fonds ne se mélangent jamais : chaque caisse porte la nature
du fonds qu'elle détient, et une écriture qui franchirait la cloison est
refusée. Cotisations, tontine à enchères, crédits avec avaliste, prestations,
sanctions, trésorerie et journal d'audit.

Le rapprochement des retenues sur salaire confronte ce que l'employeur a
prélevé à ce qu'il a reversé. Le solde de départ compense l'épargne du partant
avant de réclamer son crédit à l'avaliste. Le pointage mensuel part de la liste
des membres, pour qu'un effectif de plusieurs milliers se valide en cochant des
noms.

`Odoo 17` · `Python` · `PostgreSQL` · `OWL` · `QWeb`

### 🏦 Microfinance — modules Odoo
*Gestion de crédits et d'épargne — contribution*

Cycle complet du crédit : comptes, versements et retraits, sessions de caisse,
demandes avec validation à plusieurs niveaux, garanties, échéanciers,
remboursements et pénalités. Sécurité par rôles et traçabilité des opérations.

`Odoo` · `Python` · `PostgreSQL`

### 🎓 LinguaCampus
*Gestion d'un institut de langues*

Le cycle complet d'un apprenant — inscription, planning, facturation, suivi
pédagogique, délivrance d'attestation.

`Django` · `Django REST Framework` · `React` · `PostgreSQL`

[→ Voir le projet](https://github.com/Fanoelle/lingua-platform)

---

## Ce que j'utilise

**Odoo** — versions 15 et 17, modules métier, rapports QWeb, tâches planifiées
**Back-end** — NestJS, Django, Node.js, PostgreSQL
**Mobile** — Flutter, Dart, SQLite
**Front-end** — React, Next.js, TypeScript
**Outils** — Docker, Git, Linux

---

## Comment je travaille

**Le contexte d'usage prime sur l'élégance technique.** Une application de
caisse qui affiche « pas de connexion » au moment d'encaisser sera abandonnée
en une semaine, quelle que soit la qualité de son code.

**Les décisions non évidentes s'expliquent.** Mes projets documentent le
*pourquoi* d'un choix, pas seulement le *comment* — c'est ce qui permet d'y
revenir six mois plus tard sans tout redécouvrir.

**Les garde-fous vont dans le schéma**, pas seulement dans le code applicatif :
une erreur de programmation ne doit pas pouvoir contourner une règle métier.

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Fanoelle&show_icons=true&hide_border=true&title_color=00695C&icon_color=00695C" alt="Statistiques GitHub">
</p>
