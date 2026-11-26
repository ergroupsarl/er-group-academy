# FICHE DE TRANSFERT D'UNITÉ — Interpreter's English (E&R Group Academy)

À copier-coller dans le chat qui fabrique les unités. Remplace [N] par le numéro de l'unité.

---

## PROMPT À DONNER À L'AUTRE CHAT

Tu produis l'unité [N] du programme « Interpreter's English » (anglais pour l'interprétation officielle, anglais↔français, B2 vers C1) pour la plateforme E&R Group Academy. Pars du manuel de l'unité (PDF) que je te donne. Livre-moi **un seul fichier JSON**, `unit[N].json`, dans le format ci-dessous, **sans rien omettre**. Le chat qui intègre la plateforme ne peut pas deviner ce qui manque : tout doit être écrit.

### Règles
1. **Une seule bonne réponse** par question. Si plusieurs formes sont acceptables, mets-les dans `accepted`.
2. **Tous les textes à faire entendre** (vocabulaire, conversations, écoutes, y compris les suites « Listen to the rest » et les écoutes du manuel) sont écrits **en entier** dans `audio_scripts`, avec un identifiant unique.
3. Les exercices du manuel doivent être convertis en deux types seulement :
   - `choice` : Match, Circle, True/False, choix a/b/c. Donne 2 ou 3 options et la bonne.
   - `text` : Complete, Put in order, Find the mistake, Rewrite. Donne la réponse attendue exacte.
4. Les tâches qui ne peuvent pas être corrigées automatiquement (travail avec un partenaire, rédaction libre, photos, « My Key Questions ») ne sont **pas** des items en ligne. Mets-les dans `homework`.
5. Textes originaux : rien de copié depuis un site, un livre ou un discours existant.
6. Niveau : étudiants B2 vers C1, qui vont interpréter. Adapte la difficulté et signale-moi toute partie qui te semble trop facile.
7. Pas d'invention de faits réels (noms de personnes réelles, chiffres officiels). Personnages fictifs : Grace, Daniel, etc.

### Format du fichier `unit[N].json`
```json
{
  "unit": 1,
  "title": "Interpreter's toolkit",
  "subtitle": "Briefing, note-taking, rephrasing, numbers and proper names",
  "lessons": {
    "A": {
      "title": "Starting a briefing",
      "i_can": ["ask for key terms and documents", "ask a speaker to clarify", "rephrase an idea in other words"],
      "focus": [
        {"name": "Vocabulary", "text": "consecutive interpreting · simultaneous interpreting · …"},
        {"name": "Grammar", "text": "Could you + base verb · In other words, …"},
        {"name": "Questions", "text": "Could you repeat the figure? · What do you mean by…?"},
        {"name": "Key language", "text": "Could you clarify that point? — Of course."}
      ],
      "subs": ["<titre Listening>", "<titre Reading>", "<titre Writing>", "<titre Speaking>"],
      "listening": {
        "title": "Two speakers clarify details",
        "instruction": "Listen. Choose the answer.",
        "items": [
          {"id": "u1-a-l-1", "question": "…", "options": ["…", "…", "…"], "answer": "…"}
        ]
      },
      "reading": {
        "title": "Interpreter's briefing sheet",
        "text": "texte complet à lire",
        "items": [
          {"statement": "…", "answer": "True"}
        ]
      },
      "writing": {
        "title": "Reported speech",
        "items": [
          {"prompt": "She said that the budget ___ approved. (is / was / be)", "answer": "was", "accepted": []}
        ]
      },
      "speaking": {
        "title": "Briefing before a meeting",
        "context": "Où ? Qui ? Qui commence ?",
        "card_a": "mots et expressions utiles pour A",
        "card_b": "mots et expressions utiles pour B",
        "rows": [
          {"n": 1, "prompt_a": "consigne pour A", "prompt_b": "consigne pour B", "first": "A", "model_a": "réplique modèle de A", "model_b": "réplique modèle de B"}
        ]
      }
    },
    "B": { "...même structure que A..." }
  },
  "review": {
    "items": [{"prompt": "…(a / b)", "answer": "…", "accepted": []}],
    "self_check": ["I can …", "I can …", "I can …"],
    "recap": [{"heading": "…", "words": ["…"], "qa": [["question", "réponse modèle"]]}]
  },
  "audio_scripts": [
    {"id": "u1-a01-1", "kind": "vocabulary", "speaker": "narrator", "text": "consecutive interpreting"},
    {"id": "u1-a02-1", "kind": "conversation", "speaker": "Grace", "voice": "female", "text": "Good morning, Mr. Daniel. …"},
    {"id": "u1-a05-1", "kind": "listening", "speaker": "Speaker 1", "voice": "male", "text": "…"}
  ],
  "homework": {
    "A": "pages 5 et 6 du manuel : liste des exercices à faire à la main",
    "B": "pages 11 et 12 du manuel : liste des exercices à faire à la main"
  },
  "photos": [{"id": "U1-P01", "page": 1, "description": "…"}]
}
```

### Quantités attendues (comme les autres niveaux)
- Listening : **4** items par leçon. Reading : **1 texte + 8** vrai/faux par leçon. Writing : **8** items par leçon.
- Speaking (Emma) : **6 à 8** lignes d'échange par leçon.
- Review : **15** items pour l'unité. Self-check : **3** phrases « I can… ».
- Vocabulaire : **6** mots par leçon, tous dans `audio_scripts`.

### Avant de me répondre, vérifie
- [ ] Chaque question a une seule réponse correcte, écrite exactement comme dans `answer`.
- [ ] Chaque `id` d'audio est unique et correspond à un item ou à un texte du manuel.
- [ ] Les écoutes sont complètes (y compris « Listen to the rest » et les textes à écouter du manuel).
- [ ] Les 4 compétences sont présentes pour A et pour B.
- [ ] Rien n'est copié d'une source externe.

---

## CE QUE JE FERAI DE CE FICHIER (côté plateforme)
1. Je contrôle le fichier (format, réponses, ids). Je te dis ce qui manque.
2. Je l'intègre avec le même code pour toutes les unités, sans toucher au Centre, à l'Entreprise ni au Level 3.
3. Je teste avant et après, puis je te livre le HTML complet avec les étapes de vérification.
4. Les **audios** et **Emma** : je ne les lance **qu'avec ton accord** (coût unique OpenAI).
