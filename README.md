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

Détecte le type de projet et ne lance que ce qui s'applique : MegaLinter (saveur adaptée), sans correcteur orthographique (SPELL), copier-coller, grype ni kics (Trivy couvre les vulnérabilités ; le projet peut réactiver via son `.mega-linter.yml`), tests et e2e seulement s'ils existent, gitleaks, zizmor + actionlint (si le dépôt a des workflows), revue des dépendances (dépôt public, ou variable `DEPENDENCY_REVIEW=true`), Trivy (si Dockerfile). CodeQL reste en « default setup ».

Ajout au ruleset : comme le gardien, avec le chemin `.github/workflows/commune.yml`.
Désactiver sur un dépôt : variable Actions `CI_COMMUNE=off` (ou l'exclure du ruleset). Steam Promo Tracker garde sa propre CI.

Les actions sont en tags pour l'instant : lancer le workflow `Épingler les actions` : il affiche l’empreinte de chaque tag, à reporter dans les fichiers.
