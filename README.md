# Second cerveau IA

Un guide et un prompt pour construire, avec un assistant IA, un « second cerveau » : un dossier de fichiers texte que n'importe quel assistant peut lire pour savoir qui vous êtes, sur quoi vous travaillez et où se trouve chaque chose.

## Démarrer en 2 minutes

1. Créez un dossier vide (par exemple `cerveau`) et ouvrez-le dans un assistant IA qui a accès aux fichiers (Claude Code, Codex, Cursor…).
2. Collez le contenu de [PROMPT-INTERVIEW.md](PROMPT-INTERVIEW.md).
3. Répondez aux 15 questions. L'assistant résume vos réponses, vous les validez, puis il crée le dossier.

## Le principe

- **Des fichiers texte, pas un outil.** Du Markdown dans un dossier : lisible par tous les assistants, aujourd'hui comme demain, et versionnable avec git.
- **Une carte à l'entrée.** `AGENTS.md`, à la racine, dit qui vous êtes, comment vous parler et où est chaque chose. Il reste court (moins de 120 lignes).
- **Tout est rangé par projet.** Chaque projet a un index court, et le détail est dans des fichiers à part.
- **L'assistant lit peu, mais lit juste.** D'abord la carte, puis l'index du projet, puis seulement les fichiers utiles à la tâche.
- **Une session se termine par une sauvegarde.** Ce qui a été appris est rangé dans le bon fichier, pas laissé dans la conversation.

## Structure

```text
cerveau/
├── AGENTS.md          la carte : qui, comment, où
├── projects/
│   └── mon-projet/
│       ├── ABOUT.md   index du projet (< 80 lignes)
│       ├── CHOICES.md décisions et raisons
│       ├── ROADMAP.md prochaines étapes
│       └── files/     textes longs
├── notes/
│   ├── journal/       une note par jour (AAAA-MM-JJ.md)
│   ├── memories/      un incident ou une leçon par note
│   ├── ideas/         idées pas encore lancées
│   └── todos/         tâches hors projet
└── archives/          projets terminés
```

Ne créez un dossier que lorsqu'il y a quelque chose à mettre dedans. Les modèles de fichiers sont dans [modeles/](modeles/).

## Chaque type d'information a sa place

| Information | Où elle va |
| --- | --- |
| Statut, liens, état actuel | `ABOUT.md` du projet, une ligne par fait |
| Une décision et sa raison, une option écartée | `CHOICES.md` |
| Une tâche à faire | `ROADMAP.md` |
| Un texte long (recherche, chiffres, rédaction) | `files/` du projet |
| Un incident, une leçon, une correction | `notes/memories/` |
| Ce qui a bougé aujourd'hui | `notes/journal/` |
| Une idée, une tâche sans projet | `notes/ideas/`, `notes/todos/` |
| Une façon de travailler à appliquer partout | `AGENTS.md` |

## Les règles

1. **Une information = un seul endroit.** Ailleurs, on met un lien.
2. **`ABOUT.md` est un index, pas un stockage.** Quand un fait demande plus d'une ligne, le détail part dans un autre fichier et l'index garde une ligne avec le lien.
3. **Chaque décision s'écrit avec sa raison**, de même que chaque option écartée. Ainsi, aucune session ne refait le même débat.
4. **Les informations nouvelles sont datées.** Les dates relatives (« demain ») sont remplacées par la vraie date.
5. **On n'invente rien.** On écrit « À compléter » plutôt qu'un chiffre ou un lien deviné.
6. **Une correction répétée deux fois devient une règle écrite.**
7. **Une tâche répétée devient une procédure réutilisable** (un « skill »), jamais un prompt copié-collé.
8. **On archive au lieu de supprimer.** Le reste va à la corbeille, pas à l'effacement définitif.
9. **Pas de secrets dans le dossier** : ni mots de passe, ni clés d'accès.
10. **Une tâche = une conversation.** Cela garde l'assistant concentré et le contexte léger.

## L'usage au quotidien

| Vous dites | L'assistant |
| --- | --- |
| « nouveau projet : … » | pose 3 à 5 questions, puis crée le dossier et ses fichiers |
| « charge le projet X » | lit l'index et la roadmap, puis résume en 3 lignes où en est le projet et la suite |
| « sauvegarde » | met à jour `ABOUT`, `CHOICES`, `ROADMAP`, le journal et les leçons, puis enregistre |
| « fais le ménage » | repère les doublons, les infos périmées, les projets oubliés et les liens morts, puis propose une liste à valider |
| « fais-en une procédure » | transforme la tâche qu'il vient de faire en skill réutilisable |

## Pour aller plus loin

- **Ménage régulier** : chaque jour, une passe de consolidation (fusionner les doublons, corriger ce qui n'est plus vrai). Chaque mois, archiver les projets finis ou inactifs.
- **Brancher ses outils** : de préférence via la ligne de commande officielle de l'outil, sinon via son API. Les clés se saisissent dans le terminal, jamais dans la conversation.
- **Sauvegarde** : un dépôt git privé.

## Crédits

Méthode inspirée de la formation « Bras Droit IA » de Melvynx (codeline.app) et de son kit gratuit [ai-sprint-skills](https://github.com/Melvynx/ai-sprint-skills). Les textes de ce dépôt sont une réécriture indépendante.

Licence MIT.
