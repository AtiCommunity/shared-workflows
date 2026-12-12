# shared-workflows

Workflows communs de l'organisation AtiCommunity.

## `gardien.yml` : le gardien

Attend que **toutes les autres vérifications** du commit (checks et statuts) soient terminées, et échoue si l'une échoue. Aucune liste de noms à maintenir : il s'adapte à chaque projet (tests, e2e, CodeQL, MegaLinter… seulement s'ils existent).

- Il s'exclut lui-même, attend au moins 60 s (pour laisser CodeQL se déclarer), abandonne après 40 min.
- Permissions minimales (`checks: read`, `statuses: read`), aucune action externe.

### L'activer sur tous les dépôts

1. Organisation → **Settings** → **Rules** → **Rulesets** → **New branch ruleset**.
2. Nom : `Protection de main` ; **Enforcement status** : `Active` (ou `Evaluate` pour essayer d'abord).
3. **Target repositories** : *All repositories* (ou une sélection).
4. **Target branches** : *Include default branch*.
5. Cocher **Require workflows to pass before merging** → **Add workflow** :
   - dépôt : `AtiCommunity/shared-workflows`
   - branche/ref : `main`
   - chemin : `.github/workflows/gardien.yml`
6. Cocher aussi **Require a pull request before merging** et **Block force pushes**, puis **Create**.

Le dépôt `shared-workflows` doit autoriser l'accès à ses workflows depuis l'organisation (Settings → Actions → General → Access).

### Limites

- Le gardien ne remplace pas les vérifications : il ne fait que les attendre. Un projet sans aucune CI passe (seul le délai de 60 s s'applique).
- Pour une vérification lancée plus de 60 s après le gardien, elle peut être ratée ; l'allonger via `GRACE` si besoin.

## `commune.yml` : la CI commune

Détecte le type de projet et ne lance que ce qui s'applique :

- MegaLinter (saveur adaptée), sans correcteur orthographique (SPELL), copier-coller, grype, kics
  ni zizmor (déjà lancé à part) ; le projet peut tout réactiver via son `.mega-linter.yml` ;
- tests et e2e seulement s'ils existent ;
- gitleaks, zizmor + actionlint (si le dépôt a des workflows) ;
- revue des dépendances (dépôt public, ou variable `DEPENDENCY_REVIEW=true`) ;
- Trivy (si Dockerfile). CodeQL reste en « default setup ».

Ajout au ruleset : comme le gardien, avec le chemin `.github/workflows/commune.yml`.
Désactiver sur un dépôt : variable Actions `CI_COMMUNE=off` (ou l'exclure du ruleset).

Les actions tierces sont épinglées par empreinte. Pour en changer, lancer le workflow `Épingler les actions` :
il affiche l’empreinte de chaque tag, à reporter dans les fichiers.

Détails par type de projet :

- **Node** : version de `engines.node` (majeure), sinon LTS. `typecheck`, `test` et `build` sont lancés s'ils existent comme scripts à la racine du `package.json`.
- **Base PostgreSQL 18 de test** : activée si le script `test:all` existe, ou si la variable Actions `CI_POSTGRES=true` est posée. Elle fournit `TEST_DATABASE_URL` et `test:all` remplace `test`.
- **e2e** : si le script `e2e` existe (Chromium, `E2E_BROWSERS=chromium`, `--trace off`), en job séparé ; traces gardées 7 jours en cas d'échec.
- **MegaLinter** : si le dépôt contient un `.mega-linter.yml`, il fait foi (aucun réglage par défaut n'est ajouté, tout le code est validé) ; sinon réglages par défaut de la commune. Rapports gardés 7 jours.

## `release-please.yml` : versions et notes (réutilisable)

Workflow `workflow_call` : release-please avec `release-please-config.json` et `.release-please-manifest.json` du dépôt appelant (entrées `config-file` et `manifest-file` pour changer).
Exemple d'appel en tête du fichier ; l'appelant doit donner `contents: write` et `pull-requests: write`, et le dépôt doit autoriser « Allow GitHub Actions to create and approve pull requests ». Référencer par empreinte de commit (zizmor).
Le dépôt `shared-workflows` doit autoriser l'accès à ses workflows depuis l'organisation (Settings → Actions → General → Access).
