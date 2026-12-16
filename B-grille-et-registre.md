[← Chapitre précédent](A-glossaire.md) · [Sommaire](Readme.md) · [Chapitre suivant →](C-mentions-et-avertissements.md)

# Annexe B - La grille, le registre et les neuf cas

## 1. La grille, en trois questions

### Question 1 - Est-ce un système d'IA ?

> L'outil déduit-il sa sortie des données qu'il reçoit, ou applique-t-il une règle écrite d'avance ?

- **Règle écrite** (comparaison à une clé, filtre, formule) : pas un système d'IA, hors champ de l'AI Act. Le RGPD, lui, s'applique toujours.
- **Déduction** (modèle statistique, modèle de langage, similarité) : système d'IA. Question 2.

### Question 2 - Quel rôle tenons-nous ?

| Nous... | alors nous sommes |
|---|---|
| utilisons un outil acheté ou grand public (Claude, ChatGPT, Gemini) | **déployeur** |
| développons et mettons en service sous notre nom (Yuto) | **fournisseur**, et déployeur de ce système |
| utilisons un outil purement en interne | **déployeur** |

Un déployeur devient fournisseur s'il met son nom sur un système à haut risque, le modifie substantiellement ou en change la destination (art. 25).

### Question 3 - Quel palier ?

| Palier | La question qui tranche |
|---|---|
| **Interdit** (art. 5) | manipule-t-il le comportement, note-t-il les personnes, déduit-il des attributs sensibles, **infère-t-il des émotions en éducation** ? |
| **Haut risque** (annexe III) | sert-il à l'admission, à l'évaluation des acquis, au niveau d'enseignement, à la surveillance d'examen ? |
| **Transparence** (art. 50) | parle-t-il aux gens, génère-t-il un contenu synthétique, produit-il un deepfake, publie-t-il un texte généré d'intérêt public ? |
| **Minimal** | rien de tout cela : libre, sous l'art. 4 |

Puis : **que fait-on ?** Décision (autorisé, sous condition, abandonné) ; mention adoptée ; responsable nommé ; date de revue.

## 2. Le registre des usages

Une ligne par usage. Recommandé, non exigé - mais c'est ce qui rend la suite tenable.

| # | Usage | Famille | Outil | Public | Système d'IA ? | Rôle | Palier | Obligation ou mention | Responsable | Revue |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | *(exemple)* dialogue apprenants sur Discord | bot Nami / Yuto | Yuto | apprenants | oui | fournisseur | transparence | art. 50 point 1 + bandeau | | 2027-06 |
| 2 | | | | | | | | | | |

## 3. Les neuf cas de l'atelier

| # | Situation |
|---|---|
| 1 | Un post LinkedIn annonçant une formation, rédigé avec Claude. Aucune personne n'y est nommée ni représentée. |
| 2 | L'illustration de l'équipe, sur le site : les visages des formateurs sont générés avec Nano Banana. |
| 3 | La vidéo de présentation d'une formation : un formateur a prêté son texte, une voix de synthèse le lit. |
| 4 | Un support de cours de quarante pages, rédigé avec Claude, relu puis diffusé. |
| 5 | Un courrier de relance de convention, rédigé avec ChatGPT à partir de la liste nominative des apprenants. |
| 6 | Le mail hebdomadaire aux stagiaires, dont le texte est rédigé par un modèle. |
| 7 | Une fonction de Nami réécrite par Claude, relue, testée, fusionnée dans la branche principale. |
| 8 | Sur Discord, Nami répond à un apprenant : Yuto lui génère un exercice et son corrigé. |
| 9 | Un outil qui note automatiquement des QCM et envoie la note au carnet de suivi. |

<details>
<summary>Corrigé commenté (à ouvrir après l'atelier)</summary>

**1. Minimal.** Le texte n'informe pas le public sur un sujet d'intérêt public : aucune divulgation obligatoire. Recommandé : mention d'assistance IA en pied, par cohérence avec la charte.

**2. Deepfake (art. 50, point 4).** Image générée représentant des personnes réelles : divulgation claire obligatoire, et accord écrit préalable des personnes. Recommandé : préférer des visages génériques quand le visuel n'a pas besoin d'être identifiable.

**3. Deepfake audio (art. 50, point 4).** Voix générée imitant une voix réelle : divulgation obligatoire au début du média et dans sa description, plus consentement écrit.

**4. Minimal, avec responsabilité pédagogique.** Aucune obligation de l'AI Act de mentionner ; recommandé : mention de colophon et relecture tracée. La relecture engage celui qui signe le support.

**5. RGPD, pas AI Act.** Un prompt contenant la liste nominative des apprenants est un traitement de données personnelles : base légale, minimisation (ne pas coller la liste : travailler sur un modèle de lettre et un publipostage), information, conservation. L'AI Act n'ajoute rien ici.

**6. Minimal.** Un message adressé à des personnes identifiées n'est pas un texte publié pour informer le public : pas de divulgation exigée. Recommandé : mention "message généré automatiquement" en pied, et vérifier les données utilisées.

**7. Hors champ de l'AI Act.** Le code écrit avec une IA ne crée pas de système d'IA : ce qui compte, c'est ce que fait le logiciel. Recommandé : revue, tests, licence, traçabilité.

**8. Fournisseur, art. 50 point 1.** Le bot Nami expose Yuto, notre système d'IA : la personne qui écrit doit savoir qu'elle parle à une IA. Les ressources sont générées par un modèle : le marquage lisible par machine relève du fournisseur du système et s'appuie sur le modèle amont (art. 50 point 2). Pas de haut risque : le système ne note pas et n'oriente pas le parcours. Recommandé : bandeau "peut se tromper", correction par l'apprenant ou le formateur.

**9. À trancher, tendance haut risque.** Si la note est produite par une règle écrite (comparaison à une clé), ce n'est pas un système d'IA : hors champ. Si un modèle déduit la note, on tombe à l'annexe III point 3 b : haut risque au 2 décembre 2027, et l'exception de l'art. 6(3) est à documenter. Dans les deux cas, la note qui compte se valide par un humain.

</details>

---

[← Chapitre précédent](A-glossaire.md) · [Sommaire](Readme.md) · [Chapitre suivant →](C-mentions-et-avertissements.md)
