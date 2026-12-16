---
marp: true
theme: default
style: |
  section {background-color: #121114}
  h1,h2,h3 {color: #8393f0}
  p,ul,li,td,th {color: #ccc}
  section table {font-size: 0.85em}
  section table td {background-color: #121114}
  section table th {background-color: #272133; font-weight: bolder}
  pre {background-color: #17151a; color: #ccc}
  blockquote {border: 2px green solid; border-left-width: 15px; padding: 0.5em 15px;font-style: italic }
paginate: true
header: "AI-Act - atelier Diginamic"
footer: "![height:20px](https://raw.githubusercontent.com/DiginamicInternal/PublicAssets/refs/heads/main/Logo-diginamic-color-blk.png)"
---

# AI-Act

### Ce qui est obligatoire, ce qui ne l'est pas

<!-- Atelier d'une demi-journée, 3 h 30 pause comprise. État du droit arrêté au 16 décembre 2026. -->

---

## 🎯 Objectifs

1. Expliquer l'AI Act en cinq minutes et dire ce qu'il coûte
2. Dire, pour Claude, ChatGPT, Gemini, Yuto et le bot Nami, quel rôle nous tenons
3. Distinguer obligatoire, recommandé, libre
4. Reconnaître une mention obligatoire d'une mention de courtoisie
5. Repartir avec la grille remplie et les règles écrites

---

## Le parcours

| # | Chapitre | Durée |
|---|---|---|
| 10 | Ce qu'est l'AI Act, en bref | 25 min |
| 20 | Nos usages passés à la grille | 1 h 35 |
| 30 | Mentions, avertissements, règles | 1 h 15 |

---

## En une phrase

Le règlement (UE) 2024/1689 classe les usages de l'IA par **niveau de risque** et impose des obligations à ceux qui les mettent en service.

Il s'applique depuis le 2 février 2025, par étapes. Ce qui nous concerne est **déjà en vigueur**.

---

## Qu'est-ce qu'un système d'IA ?

C'est un programme qui **invente sa réponse** à partir de ce qu'il reçoit. Personne n'a écrit cette réponse à l'avance.

| Ce n'en est pas un | C'en est un |
|---|---|
| un QCM comparé à sa clé de correction | un chatbot qui répond (Claude, ChatGPT, Yuto) |
| un filtre, un tri, une formule | un modèle qui résume, traduit, rédige |
| la règle était écrite d'avance | la réponse n'était écrite nulle part |

La question à poser : **l'outil déduit-il, ou applique-t-il une règle déjà écrite ?**

---

## Les quatre paliers

| Palier | Ce que ça impose |
|---|---|
| Interdit - art. 5 | aucune mise en oeuvre possible |
| Haut risque - art. 6 | obligations lourdes |
| Transparence - art. 50 | informer, marquer, divulguer |
| Minimal | libre |

En plus, pour tous : **former son équipe à l'IA**. Le texte l'appelle « littératie en IA » (art. 4) : savoir ce que l'IA fait, ce qu'elle ne fait pas, où sont les risques - et pouvoir le montrer.

---

## Les deux rôles qui nous intéressent

| Rôle | Qui | Chez nous |
|---|---|---|
| Fournisseur | met en service **sous son nom** | Yuto |
| Déployeur | utilise sous son autorité | Claude, ChatGPT, Gemini |

Nami est le bot Discord qui expose Yuto : ce n'est pas une IA en soi.

---

## Les dates, au 16 décembre 2026

| Date | Ce qui s'applique |
|---|---|
| 2 février 2025 | interdits (art. 5) et formation de l'équipe (art. 4) |
| 2 août 2025 | GPAI et sanctions (art. 99) |
| 2 août 2026 | transparence (art. 50) |
| 2 décembre 2026 | marquage, deux nouveaux interdits |
| 2 décembre 2027 | haut risque, annexe III |

---

## Le risque légal

| Manquement | Plafond |
|---|---|
| pratique interdite | 35 M€ ou 7 % |
| autre obligation | 15 M€ ou 3 % |
| fausse information | 7,5 M€ ou 1 % |

- mise en demeure, suspension, retrait (art. 79)
- RGPD en plus : 20 M€ ou 4 %
- le contrat : une clause "AI Act compliant"

---

## Nos cinq familles d'usage

| Famille | Rôle | Palier |
|---|---|---|
| Communication | déployeur | minimal à transparence |
| Contenus de cours | déployeur | minimal à transparence |
| Documents et emails | déployeur | minimal (RGPD) |
| Développement logiciel | déployeur | hors champ |
| Nami et Yuto, côté apprenants | **fournisseur** | transparence |

---

## Communication : textes et images

- deepfake (image, lieu, personne réels) : **divulgation obligatoire**
- texte généré d'intérêt public : **divulgation obligatoire**
- publicité, promotion : hors obligation
- recommandé : mention sur tout visuel généré, accord écrit des visages

---

## Contenus de cours

- voix clonée, visage d'une personne réelle : divulgation + accord
- ne pas retirer le marquage lisible par machine
- aucune inférence d'émotion
- recommandé : mention de colophon, relecture tracée

---

## Contenus de cours - les mentions

| Ce que contient le support | Obligatoire ? |
|---|---|
| un diaporama, un exercice, un corrigé rédigé avec un modèle | non - aucune mention n'est due |
| la voix d'un formateur clonée, son visage généré | oui - art. 50 point 4, avec son accord |
| une illustration montrant une personne ou un lieu réels | oui - art. 50 point 4 |
| un marquage lisible par machine | dû par le fournisseur du modèle ; ne pas le retirer |

Recommandé : la mention de colophon sur chaque support.

---

## Côté apprenants

Ce que nous lui devons :

- savoir qu'il parle à une IA (art. 50 point 1)
- aucune inférence d'émotion, en cours comme en examen (art. 5)
- aucune décision sur lui sans humain (RGPD, art. 22)
- l'information sur les données traitées (RGPD, art. 13)

Ce qui lui incombe : **rien au titre de l'AI Act** - le déployeur, c'est nous.
Sa règle : ne rien écrire de personnel dans Nami.

---

## Documents et emails

- c'est le RGPD qui commande : base légale, minimisation, information
- pas de liste nominative d'apprenants dans un prompt
- pas de décision automatisée : une appréciation se signe
- pas de mention IA sur un courrier administratif

---

## Exemples - les documents

| Document | Ce qu'on fait | Mention |
|---|---|---|
| Certificat de réalisation | appréciation relue, signature humaine | aucune |
| Attestation, relevé de notes | le document engage | aucune |
| Convention, devis, programme | vérification avant envoi | aucune |
| Compte rendu, synthèse | relu | recommandée |
| Dossier PSH, santé, situation perso | jamais dans un prompt | - |

---

## Exemples - les emails

| Email | Obligation AI Act | Mention |
|---|---|---|
| Convocation, relance, réponse à un apprenant | aucune - message individuel | recommandée, ou rien |
| Mail envoyé par un outil automatique | aucune | "Message généré automatiquement." |
| Newsletter, offre de formation | aucune - publicité | "Texte rédigé avec l'assistance d'une IA." |
| Synthèse d'enquête de satisfaction | aucune | "Synthèse rédigée avec l'assistance d'une IA." |

---

## Développement logiciel

- l'AI Act ne qualifie pas le **code écrit avec** une IA
- ce qui compte : le logiciel livré est-il un système d'IA ?
- Brooke : non. Yuto : oui, donc nous sommes fournisseur
- recommandé : aucun secret ni donnée dans un prompt, revue, licence

---

## Nami et Yuto, côté apprenants

- Nami : un bot Discord. Il ne calcule rien, il transmet à Yuto
- Yuto : le système d'IA, développé et exploité par nous
- nous sommes **fournisseur** du système
- art. 50 point 1 : dire qu'on parle à une IA
- RGPD : données d'apprenants dans les échanges
- pas de haut risque **tant que rien n'est noté**
- recommandé : bandeau "peut se tromper"

---

## Les mentions obligatoires

| Situation | Texte |
|---|---|
| dialogue avec une IA | "Vous échangez avec une intelligence artificielle." |
| image réaliste | "Image générée par intelligence artificielle." |
| voix réelle | "Voix générée par intelligence artificielle." |
| texte d'intérêt public | "Texte généré par intelligence artificielle." |

---

## Les avertissements

> Nami est un bot Discord : il s'appuie sur une intelligence artificielle, qui peut se tromper. En cas de doute, demande à ton formateur.

> Ce qui ne va jamais dans un prompt : un nom d'apprenant, une note, une donnée de santé, un secret, un mot de passe.

> Un corrigé généré se vérifie avant diffusion.

---

## L'atelier : neuf cas, puis décider

1. classer le cas : système d'IA ? quel rôle ? quel palier ?
2. trier les mentions : obligatoire, recommandé, à jeter
3. écrire le bandeau de Nami
4. désigner qui tient la grille et qui revoit

---

## Atelier 1 - cas 1 à 5

Pour chacun : système d'IA ? quel rôle ? quel palier ?

| # | Cas |
|---|---|
| 1 | Post LinkedIn rédigé avec Claude, personne n'y est nommé ni représenté |
| 2 | Illustration de l'équipe sur le site : les visages des formateurs sont générés avec Nano Banana |
| 3 | Vidéo de présentation : le texte d'un formateur, lu par une voix de synthèse |
| 4 | Support de 40 pages rédigé avec Claude, relu, diffusé |
| 5 | Courrier de relance de convention rédigé avec ChatGPT, liste nominative d'apprenants dans le prompt |

---

## Corrigé - cas 1 à 5

| # | Réponse | Pourquoi |
|---|---|---|
| 1 | minimal | ni deepfake ni texte d'intérêt public : pas de divulgation |
| 2 | deepfake, art. 50 point 4 | image de personnes réelles : divulgation + accord écrit |
| 3 | deepfake audio, art. 50 point 4 | voix réelle : divulgation + consentement |
| 4 | minimal | relecture humaine ; mention de colophon recommandée |
| 5 | RGPD, pas AI Act | liste nominative dans un prompt : base légale, minimisation |

---

## Atelier 1 - cas 6 à 9

| # | Cas |
|---|---|
| 6 | Mail hebdomadaire aux stagiaires, dont le texte est rédigé par un modèle |
| 7 | Une fonction de Nami réécrite par Claude, relue, testée, fusionnée |
| 8 | Sur Discord, Nami répond à un apprenant : Yuto lui génère un exercice et son corrigé |
| 9 | Un outil note automatiquement des QCM et envoie la note au carnet de suivi |

---

## Corrigé - cas 6 à 9

| # | Réponse | Pourquoi |
|---|---|---|
| 6 | minimal | message à des personnes, pas publié pour le public ; mention en pied recommandée |
| 7 | hors champ | le code écrit avec une IA n'est pas un système d'IA |
| 8 | fournisseur, art. 50 point 1 | Nami expose Yuto, notre IA ; pas de haut risque : rien n'est noté |
| 9 | à trancher | clé écrite : hors champ. Note déduite par un modèle : haut risque (annexe III point 3 b) au 2 décembre 2027 |

---

## Atelier 2 - mentions 1 à 4

Obligatoire, recommandé, ou à jeter ?

| Mention | Sur quoi |
|---|---|
| "Vous échangez avec une intelligence artificielle." | ouverture d'une conversation avec Nami |
| "Image générée par intelligence artificielle." | visuel où figure un formateur |
| "Ce support a été rédigé avec l'assistance d'outils d'IA ; relu par l'équipe." | support de cours |
| "Texte généré par intelligence artificielle." | publication promotionnelle |

---

## Corrigé - mentions 1 à 4

| Mention | Verdict |
|---|---|
| "Vous échangez avec une intelligence artificielle." | **obligatoire** - art. 50 point 1 |
| "Image générée par intelligence artificielle." | **obligatoire** - art. 50 point 4 |
| "Ce support a été rédigé avec l'assistance d'outils d'IA..." | recommandé |
| "Texte généré par intelligence artificielle." (promo) | recommandé - la publicité n'est pas un sujet d'intérêt public |

---

## Atelier 2 - mentions 5 à 8

| Mention | Sur quoi |
|---|---|
| "Message généré automatiquement." | mail hebdomadaire aux stagiaires |
| "Voix générée par intelligence artificielle." | voix clonée d'un formateur |
| "Cette phrase a été produite par une IA." | sur chaque paragraphe d'un support |
| "Mention IA obligatoire, règlement (UE) 2024/1689" | pied d'un courrier administratif |

---

## Corrigé - mentions 5 à 8

| Mention | Verdict |
|---|---|
| "Message généré automatiquement." | recommandé |
| "Voix générée par intelligence artificielle." | **obligatoire** - art. 50 point 4 |
| "Cette phrase a été produite par une IA." (chaque paragraphe) | à jeter - sur-marquage |
| "Mention IA obligatoire..." (courrier administratif) | à jeter - inutile, contre-productif |

---

## Corrigé - le bandeau de Nami

> Nami est un bot Discord : il s'appuie sur une intelligence artificielle, qui peut se tromper. En cas de doute, demande à ton formateur. N'écris pas ici de données de santé, de mot de passe ou de coordonnées bancaires.

---

## À retenir

- quatre paliers, quatre dates : 2025, 2025, 2026, 2027
- la transparence s'applique déjà
- aucune inférence d'émotion sur un apprenant
- première question : est-ce un système d'IA ?
- le registre et la charte sont utiles, pas exigés

---

## Sources

- règlement (UE) 2024/1689 - EUR-Lex
- règlement (UE) 2026/1744 - Digital Omnibus on AI, 24 juillet 2026
- Commission européenne : page AI Act, code de pratique GPAI
- CNIL : dossier Intelligence artificielle
- état arrêté au **16 décembre 2026** - annexe D pour la méthode
