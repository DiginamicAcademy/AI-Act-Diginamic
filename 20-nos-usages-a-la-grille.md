[← Chapitre précédent](10-ce-qu-est-l-ai-act.md) · [Sommaire](Readme.md) · [Chapitre suivant →](30-mentions-et-regles.md)

# Nos usages passés à la grille

**Durée : 1 h 35.** Cinq familles d'usage, une par une : ce que nous en faisons, avec quel outil, notre rôle, ce qui est obligatoire, ce qui est recommandé, ce qui est libre.

## La grille, en trois questions

1. **Est-ce un système d'IA ?** L'outil déduit-il, ou applique-t-il une règle écrite d'avance ?
2. **Quel rôle tenons-nous ?** Déployeur (nous utilisons) ou fournisseur (nous mettons en service sous notre nom).
3. **Quel palier ?** Interdit, haut risque, transparence, minimal.

La grille détaillée et le registre sont en annexe B ; les neuf cas de l'atelier aussi.

## Vue d'ensemble

| Famille | Ce que nous produisons | Avec quoi | Notre rôle | Palier |
|---|---|---|---|---|
| Communication | textes et images publiés | Claude, ChatGPT, Yuto, Gemini / Nano Banana | déployeur | minimal à transparence |
| Contenus de cours | supports, exercices, corrigés, illustrations, voix | Claude, ChatGPT, Yuto, Gemini / Nano Banana, synthèse vocale | déployeur | minimal à transparence |
| Documents et emails | certificats, attestations, conventions, convocations, relances, comptes rendus | Claude, ChatGPT, Yuto | déployeur | minimal (RGPD au centre) |
| Développement logiciel | code, tests, documentation | Claude, ChatGPT, Yuto | déployeur des assistants, fournisseur de nos logiciels | hors champ - sauf le produit livré |
| Yuto, côté apprenants (bot Nami) | dialogue, ressources, exercices et corrigés | Yuto, exposé par le bot Discord Nami | **fournisseur** et déployeur | transparence |

---

## 1. La communication : textes et images

### Ce que nous faisons

Posts et pages, plaquettes, newsletters, visuels d'événements, vidéos, messages de voeux. Ce qui part sur le site, LinkedIn, les écrans de la formation.

### Avec quoi

Claude, ChatGPT et Yuto pour le texte ; Gemini et Nano Banana pour les images ; un outil de synthèse vocale ou vidéo le cas échéant.

### Notre rôle

Déployeur. Le fournisseur du système, c'est l'éditeur du modèle.

### Obligatoire

- **Deepfake (art. 50, point 4).** Une image, un audio ou une vidéo générée ou modifiée qui ressemble à une personne ou un lieu réel doit porter une divulgation claire. Un visuel montrant un formateur de l'équipe généré par IA est un deepfake au sens du texte : il se signale.
- **Texte généré publié pour informer le public sur un sujet d'intérêt public (art. 50, point 4).** Une prise de position, un dossier argumenté : divulgation obligatoire, sauf si une révision humaine a substantiellement modifié le texte. La publicité et la promotion ne sont pas visées.
- **Interdits (art. 5).** Aucun contenu manipulateur, aucune exploitation de vulnérabilités, aucune image intime non consentie.
- **RGPD.** Droit à l'image des personnes réelles, consentement écrit avant de générer le visage de quelqu'un.

### Recommandé, facultatif

- Mentionner "visuel généré par IA" sur **tout** visuel généré, même sans personne réelle : c'est la meilleure parade à une divulgation obligatoire qu'on aurait oubliée.
- Ne jamais générer l'image d'une personne réelle sans son accord écrit.
- Noter au registre l'outil et la date du visuel.

### Libre

Accroches, reformulations, plans d'articles, adaptations de longueur.

---

## 2. Les contenus de cours

### Ce que nous produisons, et ce que porte chacun

| Élément | Ce que l'IA y fait | Mention |
|---|---|---|
| Diaporama, support PDF | trame, rédaction, illustrations, refonte | recommandée, en colophon |
| Syllabus, déroulé, plan de séance | trame, objectifs, séquencement | recommandée |
| Exercices, énoncés, variantes | génération | recommandée |
| Corrigés | génération, reformulation | recommandée, et relecture pédagogique |
| Quiz, QCM | questions et distracteurs | recommandée |
| Fiches de révision, mémos | synthèse | recommandée |
| Capsule vidéo, audio | voix de synthèse, avatar | **obligatoire** si voix ou visage d'une personne réelle, avec son accord |
| Illustrations, schémas | images générées | recommandée ; **obligatoire** si la personne ou le lieu est réel |
| Livret d'accueil, règlement | rédaction, relecture | recommandée |

### Avec quoi

Claude, ChatGPT, Yuto ; Gemini / Nano Banana pour les images ; une voix de synthèse tierce pour l'audio.

### Notre rôle

Déployeur pour les outils tiers. Fournisseur du système quand le contenu est servi aux apprenants par Yuto, via le bot Nami (section 5).

### Ce qui est obligatoire - et ce qui ne l'est pas

- **Aucune mention n'est due pour un support de cours.** Un diaporama, un exercice, un corrigé ne sont ni une interaction avec une personne (art. 50 point 1), ni un deepfake, ni un texte publié pour informer le public sur un sujet d'intérêt public (art. 50 point 4). La ligne "ce support a été rédigé avec l'assistance d'outils d'IA" n'est exigée par aucun article.
- **Deepfake (art. 50, point 4)** : la voix d'un formateur reproduite par un modèle, son visage dans une illustration, une vidéo générée crédible : divulgation claire, et accord écrit de la personne concernée.
- **Marquage lisible par machine (art. 50, point 2)** : dû par le fournisseur du système génératif. Côté nous : **ne pas le retirer** quand il existe.
- **Interdits (art. 5)** : aucun dispositif d'inférence d'émotion pendant un cours ou un examen ; aucun contenu manipulatoire.
- **RGPD** : aucune copie, aucun nom d'apprenant dans un prompt ; aucune donnée d'apprenant sensible.

### Recommandé, facultatif

- La mention de colophon : "Ce support a été rédigé avec l'assistance d'outils d'IA ; son contenu a été relu et validé par l'équipe pédagogique."
- La mention sur un exercice ou un corrigé généré : "Exercice généré par intelligence artificielle, relu par le formateur."
- Relire et corriger : un modèle se trompe avec assurance, y compris dans un corrigé.
- Dire aux apprenants que la formation a recours à l'IA (section 6).

### Libre

Explications complémentaires, plans de séance, reformulations, traductions.

---

## 3. Les documents administratifs et les emails

### Ce que nous faisons

| Document ou email | Destinataire | Ce que l'outil IA y fait |
|---|---|---|
| Certificat de réalisation, attestation | apprenant, financeur, OPCO | rédaction de l'appréciation, mise en forme |
| Convention de formation, devis, programme | apprenant, entreprise | rédaction, relecture |
| Convocation, convocation de rattrapage | apprenant | rédaction |
| Relance : pièce manquante, convention non signée, émargement | apprenant, entreprise | rédaction |
| Livret d'accueil, règlement intérieur, charte | apprenant | relecture, reformulation |
| Relevé de notes, bulletin | apprenant | mise en forme |
| Compte rendu de réunion, synthèse d'enquête de satisfaction | équipe, direction | synthèse de textes libres |
| Réponse à un apprenant sur son évaluation | apprenant | brouillon, reformulation |
| Dossier PSH, situation de santé ou personnelle | équipe restreinte | **jamais** : données sensibles |
| Newsletter, offre de formation | abonnés | rédaction |

### Avec quoi

Claude, ChatGPT, Yuto.

### Notre rôle

Déployeur ; et **responsable de traitement** au sens du RGPD - c'est nous, pas l'outil.

### Obligatoire

- **RGPD, et c'est le vrai sujet** : base légale, minimisation (ce qui entre dans le prompt), information des personnes, durée de conservation. Jamais de données de santé, de situation personnelle ou de notations dans un outil grand public.
- **Pas de décision automatisée** sur une personne sans intervention humaine : une appréciation administrative se signe.
- **Art. 50, point 4** : un texte institutionnel publié et argumenté, s'il est généré, se signale. Un mail individuel, une convocation, une relance ne sont pas visés.

### Recommandé, facultatif

- La signature reste humaine : lire avant de signer.
- Ne pas apposer de mention IA sur un courrier administratif : inutile, et contre-productif.
- Conserver trace de l'outil utilisé dans le dossier de travail, pas dans le document.

### Les trois familles, et la règle de chacune

| Famille | Exemples | Ce qu'on fait |
|---|---|---|
| **Le document qui engage ou qui prouve** | certificat de réalisation, attestation, convention, relevé de notes | signature humaine, **aucune mention IA sur le document**, trace de l'outil au dossier |
| **Le document de travail** | compte rendu, synthèse, note, trame | mention recommandée si le texte est généré, relecture |
| **Le message individuel** | convocation, relance, réponse à un apprenant | rédaction assistée libre, pas de mention, vérifier ce qui entre dans le prompt |

### Libre

Mise en forme, synthèse, traduction, reformulation.

---

## 4. Le développement logiciel

### Ce que nous faisons

Code, tests, revues, documentation, scripts, requêtes. Nos logiciels : Nami, Brooke, et ce qu'on nous demandera demain.

### Avec quoi

Claude, ChatGPT, Yuto.

### Notre rôle

Déployeur des assistants de code ; **fournisseur** des applications que nous éditons - mais seulement si l'application est elle-même un système d'IA.

### Obligatoire

- **L'AI Act ne qualifie pas le code écrit avec une IA.** Ce qui compte, c'est si le logiciel livré est un système d'IA au sens de l'article 3 : est-ce qu'il déduit ? Brooke gère des sessions, des évaluations et des documents : pas d'inférence, pas de système d'IA, même écrit à 100 % avec un assistant. Nami, le bot Discord, ne calcule rien : il transmet à Yuto, qui est le système d'IA - nous en sommes fournisseur.
- **GPAI** : les obligations des modèles à usage général (documentation technique, politique de droits d'auteur, résumé des contenus d'entraînement) pèsent sur l'éditeur - OpenAI, Anthropic, Google - pas sur nous.

### Recommandé, facultatif

- Ne jamais coller dans un prompt : un secret, un identifiant, une donnée d'apprenant, un morceau de code sous licence incompatible.
- Relire et tester le code généré ; tracer l'usage de l'IA dans la description de la PR.
- Vérifier la licence du code généré.
- Déclarer l'usage de l'IA dans le README du projet.

### Libre

Complétion, génération de tests, refactoring, explications.

---

## 5. Nami et Yuto, côté apprenants

### Ce que c'est

**Nami est un bot Discord** : il ne calcule rien, il transmet le message à **Yuto** et renvoie la réponse. **Yuto est le système d'IA** - nous le développons, nous l'exploitons, il tourne chez nous.

Côté apprenant : un bot qui dialogue et génère des ressources à la demande - cours, exercices, corrigés, explications. Il ne note pas, n'évalue pas, n'oriente pas le parcours.

### Notre rôle

**Fournisseur** du système d'IA (Yuto), mis en service sous notre nom pour des tiers, et **déployeur** de ce même système. Le bot n'y change rien : ce qui est mis en service, c'est l'IA derrière lui.

### Obligatoire

- **Art. 50, point 1.** La personne qui écrit à Nami doit savoir qu'elle parle à une IA - c'est acquis, et c'est à maintenir dans chaque interface, Discord comprise.
- **Art. 50, point 2.** Marquer les sorties synthétiques de façon lisible par machine, dans la mesure où cela est techniquement possible : on s'appuie sur le marquage du modèle amont et on documente ce qui est fait.
- **RGPD.** Les échanges contiennent des données d'apprenants : information, minimisation, durée de conservation, accès. C'est le gros morceau de ce dossier.
- **Art. 5.** Aucune inférence d'émotion dans le dialogue.
- **Annexe III, point 3 b : hors champ en l'état.** Le système n'évalue pas les acquis. Le jour où il note, apprécie ou oriente le parcours, le régime du haut risque s'applique au 2 décembre 2027 - documentation, journalisation, contrôle humain.

### Recommandé, facultatif

- Afficher : "Nami est un bot Discord : il s'appuie sur une intelligence artificielle, qui peut se tromper. En cas de doute, demande à ton formateur."
- Journaliser et borner la durée de conservation des échanges.
- Dire aux apprenants quelles données sont traitées.

### Libre

Le choix des modèles amont et de l'interface.

---

## 6. Les apprenants : ce que nous leur devons

### Ce que nous lui devons

| Ce qu'il peut attendre de nous | Fondement | Concrètement |
|---|---|---|
| Savoir qu'il parle à une IA | art. 50, point 1 | la mention à l'ouverture de Nami |
| Ne jamais être l'objet d'une inférence d'émotion | art. 5, point 1, f | aucun dispositif de détection d'émotion, en cours comme en examen |
| Qu'aucune décision soit prise sur lui sans humain | RGPD, art. 22 | une note, une appréciation : une personne décide et signe |
| Être informé des données traitées | RGPD, art. 13 | qui traite quoi, pour quoi, combien de temps, quels droits |
| Pouvoir saisir l'autorité de surveillance | art. 85 | le droit de réclamation existe ; il n'a pas à être affiché |
| Être informé si un système à haut risque décide pour lui | art. 26, point 11 | le jour où nous automatiserons l'évaluation (2 décembre 2027) |

### Ce qui lui incombe

**Rien au titre de l'AI Act.** L'apprenant n'est ni fournisseur ni déployeur : celui qui met le système en service sous son autorité, c'est nous. Un apprenant qui écrit à Nami le fait dans le cadre que nous avons fixé.

Ce que nous lui demandons relève de la règle pédagogique, pas de la loi :

- déclarer l'usage d'une IA dans ses rendus, si la règle est posée ;
- ne pas écrire dans Nami de données de santé, de mot de passe ou de coordonnées bancaires - c'est la consigne du bandeau ;
- ne pas faire produire par un outil ce qui doit être sa propre production.

### Ce que nous lui disons, en début de formation

> Dans cette formation, nous utilisons des outils d'IA pour préparer les supports et les exercices ; ils sont relus par le formateur. Nami, sur Discord, est un assistant automatisé : il peut se tromper.

---

## Le tableau de synthèse

| Ce que nous faisons | Rôle | Obligatoire aujourd'hui | Recommandé |
|---|---|---|---|
| Publier un visuel généré montrant une personne réelle | déployeur | divulgation (art. 50 point 4) | consentement écrit, mention systématique |
| Publier un texte généré d'intérêt public | déployeur | divulgation (art. 50 point 4) | mention d'assistance IA partout |
| Rédiger un support de cours assisté | déployeur | relecture humaine (responsabilité pédagogique) | mention de colophon |
| Voix clonée d'un formateur | déployeur | divulgation + consentement | mention au générique |
| Courrier ou convention assisté | déployeur, responsable de traitement | RGPD : minimisation, information | trace de l'outil au dossier |
| Code assisté | déployeur | aucune, sauf si le logiciel est un système d'IA | revue, tests, licence |
| Nami bot Discord + Yuto dialogue et génère | fournisseur | art. 50 point 1, RGPD | bandeau "peut se tromper" |

## Les obligations qui sont déjà les nôtres

1. **Art. 4 - littératie** : sensibiliser l'équipe et en garder la trace. Cet atelier en est une.
2. **Art. 50 point 1** : tout système qui parle directement à une personne se déclare comme IA.
3. **Art. 50 point 4** : divulguer les deepfakes - image, voix, vidéo d'une personne réelle.
4. **Art. 50 point 4** : divulguer un texte généré publié sur un sujet d'intérêt public.
5. **Art. 50 point 2** : ne pas retirer le marquage des contenus synthétiques, s'appuyer sur celui des modèles.
6. **Art. 5** : aucune inférence d'émotion sur un apprenant, en cours comme en examen.
7. **RGPD** : information, minimisation, base légale, durée de conservation.

## Ce qui n'est pas obligatoire, et qu'on croit l'être

- marquer **tous** les contenus générés - hors deepfake et texte d'intérêt public, c'est un choix de la maison ;
- déclarer chaque usage d'IA dans un registre - utile, non exigé ;
- écrire une charte - utile, non exigée ;
- tenir un registre des usages - utile, non exigé.

---

[← Chapitre précédent](10-ce-qu-est-l-ai-act.md) · [Sommaire](Readme.md) · [Chapitre suivant →](30-mentions-et-regles.md)
