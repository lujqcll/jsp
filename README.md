# Objectif : suivi des calories pour perdre du poids

Une web-app (PWA) qu'on installe sur iPhone depuis Safari. Elle marche hors connexion et ses données restent sur le téléphone.

## Installer sur iPhone
1. Ouvrir l'adresse de l'app dans **Safari**.
2. Bouton **Partager** → **Sur l'écran d'accueil** → **Ajouter**.
3. Lancer l'app depuis son icône : elle s'ouvre en plein écran, comme une vraie app.

## Fonctions
- Objectif calorique calculé avec la formule de Mifflin-St Jeor, et le calcul détaillé dans l'onglet Profil.
- Ajout des calories en direct (repas, calcul depuis l'étiquette pour 100 g, favoris, ajouts récents).
- Séances de sport (on peut choisir d'en ajouter la moitié au budget du jour).
- **Journée non liée à minuit** : après 0 h, l'app demande à chaque ouverture si on passe à une nouvelle journée.
- Historique : moyenne sur 7 jours, part des jours dans l'objectif, série en cours et meilleure série, graphique sur 14 jours.
- Poids : uniquement les chiffres des pesées (courbe, écart depuis le début, pesée la plus basse). L'objectif calorique se recalcule à chaque pesée.
- Minuteur par intervalles (exercices, rounds, travail/repos, bips) qui note la séance à la fin.
- Sauvegarde et restauration au format JSON.
