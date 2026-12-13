# Hub des révisions

Portail local regroupant quatre outils de révision dans une interface cohérente :

- **Systèmes & réseaux (SISR)** : fiches, quiz, cartes mémoire, statistiques et calcul IP.
- **Arithmétique & algorithmique** : cours, exemples, exercices corrigés et checklist.
- **Vocabulaire anglais** : cartes mémoire, quiz et liste anglais-français.
- **Verbes irréguliers** : 128 verbes, rappel actif, entraînement et répétition espacée.

## Démarrer

Ouvre `index.html` dans un navigateur. Le projet est statique et ne nécessite ni installation ni compilation. Certaines pages chargent leurs polices, icônes ou styles depuis des CDN et ont donc besoin d’une connexion internet pour ces éléments. Les progressions des outils qui les proposent restent dans le stockage local du navigateur utilisé.

Les progressions ne sont pas enregistrées dans les fichiers du projet ni synchronisées. Selon le navigateur, ouvrir une page sous une nouvelle URL locale (`file://`) ou la publier peut créer un espace de stockage distinct. Ne change pas les clés de stockage sans prévoir une migration.

Pour tester avec un serveur local, ouvre un terminal dans le dossier du projet et lance `py -m http.server 8000`, puis visite `http://localhost:8000`.

Les outils et ressources sont rangés sous `modules/`. Le thème commun est défini dans `assets/revision-theme.css` et partagé par les quatre pages.

## Ajouter une matière

1. Crée `modules/<slug>/index.html` pour la nouvelle matière. Range ses scripts, données et ressources propres dans ce même dossier (ou un sous-dossier `assets/` si nécessaire).
2. Dans sa page, charge le thème partagé avec `<link rel="stylesheet" href="../../assets/revision-theme.css">` et ajoute un lien de retour vers `../../index.html`.
3. Ajoute une carte dans la section `#module-list` de `index.html`. Utilise un lien relatif vers `modules/<slug>/index.html`, une description courte, un tag et des mots-clés dans `data-search`.
4. Le total affiché dans `.module-count` est calculé automatiquement depuis les cartes; ajoute ou retire uniquement la carte concernée.
5. Vérifie que la page s’ouvre depuis le HUB et que son lien de retour fonctionne. Teste aussi l’affichage mobile et la recherche du HUB.

## Consignes pour les prochaines modifications et IA

Si une IA reprend ce projet, elle doit commencer par ce README et examiner le module concerné avant de modifier quoi que ce soit. Le but est d’ajouter ou d’améliorer la matière demandée dans cette structure centrale, pas de recréer un second HUB ni de recopier un module ailleurs.

- Conserve les contenus, exercices, fonctions et progressions existants, sauf demande explicite contraire.
- Réutilise le thème partagé ; ne crée pas une deuxième copie de la feuille de style.
- Garde les chemins relatifs : le projet doit fonctionner depuis son dossier, sans dépendre d’un chemin propre à une machine.
- Fais des changements ciblés qui répondent à la demande; ne refactorise pas les autres matières sans raison.
- N’ajoute pas de dépendance, de service externe ni de collecte de données sans nécessité et accord explicite.
- Garde l’interface en français, responsive, accessible au clavier et cohérente avec les autres modules.
- Après chaque changement, vérifie les liens, les scripts concernés et le lancement du HUB.
- Si tu ajoutes une bibliothèque ou un contenu tiers, conserve sa licence et indique clairement son emplacement et son usage.

Le fichier `CNAME` conserve le domaine précédemment associé au vocabulaire; placé à la racine, il fera pointer ce domaine vers le HUB lors d’un déploiement GitHub Pages. Le fichier `modules/vocabulaire/LICENSE` conserve la licence du module d’origine.

## Structure

```text
revision/
├── index.html
├── README.md
├── CNAME
├── assets/
│   └── revision-theme.css
└── modules/
    ├── arithmetique/
    ├── sisr/
    ├── verbes-irreguliers/
    └── vocabulaire/
        ├── index.html
        ├── vocabulaire.js
        └── LICENSE
```