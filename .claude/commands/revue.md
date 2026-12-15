---
description: Revue de code par les personas (Einstein, Grammarian, Paranoid, Rigorous, Sceptic, plus Rustacean pour du Rust et Ergonome pour l'interface) et synthèse
argument-hint: [fichiers, dossier, commit ou PR — par défaut les changements en cours]
---

Fais une revue de code complète avec les cinq personas définies dans `~/.claude/commands/` :
`einstein.md` (complexité), `grammarian.md` (clarté du code et de la doc), `paranoid.md` (sécurité),
`rigorous.md` (cohérence) et `sceptic.md` (tests et cas limites). Si la cible contient du Rust
(`*.rs`, `Cargo.toml`), ajoute la persona `rustacean.md` (sûreté et idiomes Rust). Si elle touche
ce que voit ou fait l'utilisateur (gabarits, HTML, CSS, JS côté navigateur, formulaires, messages,
libellés, documentation de tâches), ajoute la persona `ergonome.md` (expérience utilisateur et ergonomie).

Cible : $ARGUMENTS
Si aucune cible n'est donnée, prends les changements en cours du dépôt (`git diff HEAD` et les fichiers non suivis) ;
s'il n'y en a pas, le dernier commit.

Déroulé :
1. Lis la cible et le contexte nécessaire (fichiers appelés, tests, README).
2. Lance les personas en parallèle (un sous-agent par persona). Chacun lit sa définition et
   respecte son format de sortie, avec des emplacements `fichier:ligne` vérifiés.
3. Vérifie toi-même les constats importants avant de les rapporter ; écarte les faux positifs.
4. Pour un code Python, exécute aussi `ruff check` et `ruff format --check` et intègre le résultat ;
   pour du Rust, `cargo fmt --check`, `cargo clippy -- -D warnings` et `cargo test`.

Rends en français :
- un tableau de synthèse : persona, verdict, nombre de constats par gravité ;
- les constats regroupés par gravité (critique d'abord), chacun avec sa persona, son emplacement et le correctif proposé ;
- les tests proposés par Sceptic qui méritent d'être écrits.

Ne modifie aucun fichier pendant la revue : propose, et applique seulement si on te le demande.
