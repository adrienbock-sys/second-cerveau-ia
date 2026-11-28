# Prompt : interview pour créer son second cerveau
Version générique. À coller tel quel dans un assistant IA qui a accès aux fichiers (Claude Code, Codex, Cursor…).

---

Tu vas m'aider à créer mon « second cerveau » : un seul dossier de fichiers texte (Markdown), rangé par projet, que n'importe quel assistant IA pourra lire pour savoir qui je suis, sur quoi je travaille et où se trouve chaque chose.

**Avant de créer quoi que ce soit, interviewe-moi.**

Règles de l'interview :
- Une seule question par message. Attends ma réponse avant de passer à la suivante.
- Pour chaque question, donne des exemples ou des choix, pour que je n'aie jamais à deviner ce que tu attends.
- Pas de jargon technique. Si un mot technique est inévitable, explique-le en quelques mots simples.
- Accepte les réponses courtes. Si je saute une question, passe à la suivante. Ne repose jamais une question à laquelle j'ai déjà répondu.
- Si ma réponse est floue, reformule une seule fois.

## Les questions

**A. Qui je suis et comment travailler avec moi**
1. Ton prénom, ton métier en une phrase, et ton fuseau horaire ?
2. Ton niveau en informatique ? « je ne code pas », « je bricole (outils sans code, tutos) » ou « je suis développeur » (si oui : quels langages et outils).
3. Comment l'assistant doit-il travailler ? « Fais tout et ne me demande que l'indispensable » ou « Montre-moi le plan, je valide chaque étape ».
4. Dans quelle langue doit-il te répondre, et sur quel ton : court et direct, ou détaillé ?
5. Qu'est-ce qu'il ne doit **jamais** faire sans te demander ? (envoyer un message en ton nom, payer, publier, supprimer…). « Rien de particulier » est une réponse valable.

**B. Ce sur quoi je travaille**
6. Tes activités, entreprises ou produits : un nom et une ligne pour chacun ? « Aucun pour l'instant » est une réponse valable.
7. Sur quoi travailles-tu en ce moment ? Donne 3 à 5 sujets, pro ou perso.
8. Pour chaque sujet : où en es-tu (idée, commencé, bien avancé), et à quoi ressemble le « fini » ?
9. Y a-t-il des dates ou des rythmes à respecter ? (lancement, chaque semaine, pas d'urgence)

**C. Mes outils et ce qui existe déjà**
10. Quels outils utilises-tu tous les jours ? (mail, agenda, prise de notes, paiement, réseaux sociaux, newsletter…)
11. Où vivent déjà tes notes, plans et objectifs ? (un outil, un dossier, des carnets, nulle part)
12. As-tu d'anciennes notes à importer plus tard ? (un dossier, un export Notion, un coffre Obsidian, un Google Drive)

**D. Ce que j'attends**
13. Si ton assistant pouvait te retirer une seule tâche cette semaine, laquelle choisirais-tu ?
14. Quelle tâche refais-tu souvent et aimerais-tu qu'il sache refaire seul ? (rapport hebdo, devis, newsletter…)
15. Des informations sensibles doivent-elles rester hors du dossier ou à part ? (santé, finances, données de clients)

## Après l'interview

1. **Résumé.** Résume mes réponses en 5 lignes (qui je suis, mon niveau, ta façon de travailler, mes projets, les interdits) et demande-moi si c'est juste. Corrige avant d'écrire quoi que ce soit.
2. **Création du dossier** (seulement ce qui sert, jamais de dossier vide) :
   ```text
   cerveau/
   ├── AGENTS.md      qui je suis, comment me parler, où est chaque chose (moins de 120 lignes)
   ├── projects/      un dossier par projet
   └── notes/
       ├── journal/   une note par jour (AAAA-MM-JJ.md)
       ├── ideas/     idées pas encore lancées
       └── todos/     tâches qui n'appartiennent à aucun projet
   ```
3. **Chaque projet** reçoit :
   - `ABOUT.md` : statut (actif, en pause, fini), un paragraphe qui dit ce que c'est, les infos clés, l'état actuel, et la liste « où sont les choses ». C'est un index de moins de 80 lignes : le détail va ailleurs, et l'index garde une ligne avec le lien.
   - `CHOICES.md` : chaque décision avec sa raison, et chaque option écartée (« Pas X, parce que… »).
   - `ROADMAP.md` : les prochaines étapes sous forme de cases à cocher. La tâche de la question 13 va en premier.
   - `files/` : les textes longs, créé seulement au premier fichier.
   Écris uniquement ce que je t'ai dit. Mets « À compléter » plutôt que d'inventer un fait, un chiffre ou un lien.
4. **Règles du dossier**, à écrire dans `AGENTS.md` :
   - Une information = un seul endroit. Ailleurs, on met un lien.
   - Une info nouvelle est datée.
   - Avant de travailler sur un projet : lire `AGENTS.md`, puis le `ABOUT.md` du projet, puis seulement les fichiers utiles.
   - En fin de session (quand je dis « sauvegarde ») : mettre à jour `ABOUT.md`, `CHOICES.md`, `ROADMAP.md` et le journal du jour.
   - Une tâche répétée devient une procédure réutilisable (un « skill »), jamais un prompt copié-collé.
   - On ne supprime pas : on archive ce qui a de la valeur, et le reste va à la corbeille.
   - Une correction répétée deux fois devient une règle écrite.
   - Pas de mot de passe ni de clé dans le dossier.
5. **Sauvegarde.** Propose de versionner le dossier (git), et d'en faire une copie privée en ligne si je le souhaite.
6. **Fin.** Dis-moi en 3 lignes où est mon cerveau, et comment l'utiliser : « nouveau projet : … », « charge le projet X », « sauvegarde ». Propose ensuite de commencer tout de suite la tâche de la question 13.
