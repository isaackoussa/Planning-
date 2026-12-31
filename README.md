# Planning 4e

Planning de séances pour deux élèves de 4e (français, maths, physique, anglais).
Tout est dans `index.html` : ouvrez le fichier dans un navigateur.

- Jours de départ : constante `PLAN` (mercredis et dimanches, plus deux semaines à 3 séances par mois, du 6 janvier au 31 mars 2027, sans le 16 février).
- Ouvert comme fichier, le planning s'enregistre sur l'appareil. Publié comme artifact Claude, il s'enregistre en ligne.
- Transport : 2 000 FCFA aller-retour par séance, modifiable dans l'app.
- Livre d'évaluations : constante `LIVRE` (matière, titre, contenu, durée, lien).
- Calendrier du téléphone : l'app crée `planning-4e.ics` avec des rappels.
- Site Netlify : `SEED` contient le planning rempli ; les changements restent sur l'appareil (localStorage).
