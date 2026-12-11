# TODO Projet

Le fil conducteur du quotidien : ce qui est fait, ce qui est en cours, ce qui vient ensuite, et ce qu'on refuse de faire maintenant. Les grandes lignes vivent dans `doc/about-project.md` § 4 (feuille de route V1) ; ici, ce sont les tâches concrètes, une ligne = une tâche faisable en une session.

Chaque tâche de « À faire » correspond à une issue Git (n°) et à une branche (`doc/git-workflow.md` § 2).

<br>

## Fait

- **16/11/2026 — Docs** : cahier des charges refondu en about-project v3.0 (stack Rust + React + PostgreSQL actée, déploiement 3 serveurs, CI/CD dès le premier jour).
- **16/11/2026 — Docs** : guides de style réécrits — rust (à la place du guide C#), react, api, sql (T-SQL → PostgreSQL), git-workflow complété.
- **16/11/2026 — Docs** : modèle métier v2 (`doc/domain-model.md`) + schéma initial rédigés.
- **22/11/2026 — Environnement** : poste Windows complet et vérifié : Git 2.56.1, Rust 1.100.0, Node 26.13.1 LTS, PostgreSQL 16.11, VSCodium, auth SSH GitHub (`Sicard1864`) opérationnelle.
- **22/11/2026 — Dépôt** : repo GitHub structuré (`doc/`, `back/`, `front/`), licence GPL-3.0, .gitignore, README complet avec badge CI, doc normalisée en kebab-case.
- **22/11/2026 — Base** : migration initiale `0001_initial_schema` appliquée (24 tables, schéma `app`), migrations up/down vérifiées.
- **22/11/2026 — Squelettes** : crate `sigre-back` (Axum + SQLx, `/health` → `OK db=1` vérifié en local), front Vite `react-ts` (ESLint).
- **23/11/2026 — Tâche 0 terminée** : CI GitHub Actions **verte** (fmt, clippy, migrations, tests, build front) + badge ; branche `develop` créée, `main` protégée (PR obligatoire) ; description + topics du repo ; `back/.env.example` ; README enrichi (Docker, Versions testées, corrections).
- **23/11/2026 — Tâche 1 terminée** : virtualisation activée (BIOS), Docker Desktop opérationnel, `docker-compose.yml` + Dockerfiles (cache cargo-chef), migrations automatiques au démarrage (`sqlx::migrate!`), pile complète par une commande, `/health` joignable depuis le conteneur (fix `0.0.0.0`).
- **23/11/2026 — Tâche 2 terminée** : arbitrage `public_id` **acté : UUID externe, BIGINT interne jamais exposé** (anti-énumération) ; migration `0002` ; `GET /api/v1/questions` validé bout en bout (UUID dans la réponse, page React affichant « flashcard — private ») ; CORS à liste explicite (5173, 8080) ; module `problem.rs` (ProblemDetails RFC 9457) ; workflow branches/PR en place.
- **24/11/2026 — Tâche 3 terminée** : comptes — migration `0003` (`account.public_id`, UUID externe, BIGINT jamais exposé, même logique que 0002) ; `POST /api/v1/accounts` : validations maison (pseudo, email, mot de passe ≥ 12 caractères, recommandation ANSSI), rejets en ProblemDetails via l'extracteur `JsonBody` (pas de crate validator) ; Argon2id + poivre via `spawn_blocking` ; conflit → `409` via index unique ; `201` avec `Location: /api/v1/accounts/me` ; 9 tests `#[sqlx::test]` (base éphémère par test). *Arbitrages : validateurs écrits à la main assumés ; comptes anonymes reportés à la tâche 7.*
- **24/11/2026 — Tâche 4 terminée** : authentification — `POST /api/v1/auth/login` et `/auth/refresh` ; `401` générique avec égalisation de timing (hash factice) ; JWT d'accès 15 min + refresh rotatif UUID v4 stocké en SHA-256 hex (rotation transactionnelle, réutilisation → révocation de la famille) ; extracteur `CurrentUser` (jeton manquant/invalide/expiré) ; rate limiting mémoire fenêtre fixe (login 10/min, refresh 10/min, inscription 5/min) ; `GET/PATCH/DELETE /api/v1/accounts/me` (PATCH : champ absent = inchangé ; DELETE : anonymisation RGPD transactionnelle + révocation des refresh) ; CORS étendu à PATCH/DELETE ; Swagger en debug ; migration `0004` ; 14 tests (flux noir via l'API). *Arbitrages « au plus simple » : jetons dans le corps JSON (pas de cookie) ; limiter mémoire à remplacer si multi-instances.*
- **Leçons intégrées** : signature des handlers Axum (le bound `Handler` pointe la signature, pas le corps) ; checksum SQLx octet par octet → `.gitattributes` `*.sql eol=lf` (une migration appliquée ne se retouche jamais) ; `target/` sans slash initial dans .gitignore ; `search_path TO app, public` pour le carnet sqlx.
- **Leçons intégrées (tâches 3 & 4)** : poivre oublié dans le hash, attrapé par clippy, pas par les tests ; pas de joker de chemin dans `SwaggerUi` (conflit de routes sous Axum 0.8 sinon) ; `Transaction` se paramètre par `Database`, pas par pool ; 401 identique que le compte existe ou non, avec hash factice pour égaliser le temps de réponse ; branche distante supprimée ≠ PR mergée, ça se vérifie par `git log` sur `develop` ; `cargo fmt` avant chaque push, la CI l'exige.

<br>

## En cours

- **Tâche 5 — Contenu** : à lancer — créer l'issue + la branche (`feat/api-v1-content` ou équivalent), puis implémenter `tag`, `question_type`, `question`/`answer` et les statuts de publication (détail et DoD : « À faire » ci-dessous et `doc/about-project.md` § 4).

<br>

## À faire

Ordonné par priorité : chaque étape dépend des précédentes (le détail et les « definition of done » sont dans `doc/about-project.md` § 4).

- **5. Contenu** : `tag`, `question_type`, `question`, `answer`, publication (`private`/`pending_review`/`published`), endpoints de création et de lecture.
- **6. Moteurs SM-2 + Elo** : implémentation pure et testée (SM-2 par question, Elo par tag, pipeline `attempt` transactionnel : SM-2 → Elo → historique). *Le cœur différenciant du projet — conversation Vibe dédiée.*
- **7. Pratique** : `practice_session`, sélection des questions dues, soumission de tentative, réponse avec `srs` et `elo_deltas` (l'exemple canonique de `doc/style-api.md` § 13) ; comptes anonymes (reportés depuis la tâche 3).
- **8. Groupes et devoirs** : `study_group`, membres et rôles, `assignment` avec seuil 17/20, suivi des résultats par le propriétaire.
- **9. Mise en ligne** : images Docker des 3 serveurs (ébauchées), déploiement (VPS français ou équivalent), HTTPS, sauvegardes PostgreSQL testées, premier tag `v0.1.0`.

<br>

## Points à voir

Questions ouvertes, à trancher quand on les rencontre :

- **Auth** : changement de mot de passe (et mot de passe oublié) ; cookies `HttpOnly` vs jetons dans le corps de réponse ; rate limiting par IP et partagé entre instances (le limiter mémoire global actuel vaut pour une seule instance).
- **Contenu** : comment versionner une question déjà utilisée dans des tentatives quand on la corrige (l'historique des notes doit rester interprétable) ?
- **Juridique** : consentement parental pour les moins de 15 ans (RGPD, article 8) — à arbitrer avant l'ouverture réelle aux élèves.
- **Elo** : biais de population (les premiers contributeurs fixent la difficulté initiale des questions) — prévoir une période de calibration et une note dans `doc/domain-model.md` § 9.
- **Ops** : choix de l'hébergeur (VPS français ?) et stratégie de sauvegarde/restauration testée.

<br>

## À ne pas faire pour l'instant

Pas important, pas maintenant, ou compliqué pour pas grand chose :

- **Kubernetes** : Docker Compose d'abord ; K3s seulement si le projet dépasse réellement une machine (le cœur du sujet, c'est PostgreSQL persistant, pas l'orchestration).
- **Gamification** : badges, succès, chaîne quotidienne (flamme) — le cœur pédagogique d'abord (`doc/about-project.md` § 6).
- **Notifications** : rappels par email/web push, défis quotidiens notifiés.
- **Communauté** : forum, chat, commentaires — après la boucle élève/professeur.
- **Exercices avancés** : dictée, reconnaissance vocale, contrôles scannés corrigés.
- **Techno** : pgvector / recommandation par plongements, WebAssembly, QUIC, offline-first.
- **Front** : mode sombre (palette prête dans le CDC, implémentation plus tard), i18n anglais.
