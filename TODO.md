# Tâches de Pax

Feuille de route lue par la page Projets de Rick. Une tâche faite : remplacer `[ ]` par `[x]`. Priorité : **P1** maintenant, **P2** ensuite, **P3** plus tard. Ne pas modifier ni dupliquer l'identifiant en fin de ligne (`<!-- … -->`). Une tâche **Terrain** ou **Décision** revient à Thibault.

## 0. Partie réelle

Maintenant · environ 1 j · **Fini quand** : la spec 001 est livrée.

- [ ] **Refaire cinq tours en 1939** — Terrain · `pax` · 0,5 j · P1 <!-- p0-cinq-tours -->  
  Critère 23 : la carte bouge, les chiffres ne montent plus tous ensemble, le diagnostic est lisible.
- [ ] **Comparer deux ou trois modèles locaux et choisir le modèle par défaut** — Terrain · `pax` · 0,5 j · P2 <!-- p0-choix-modele -->  
  Même partie pour chacun ; noter durée et qualité dans la spec 001.

## 1. Menu roue

Ensuite · environ 2,2 j · **Fini quand** : la spec 002 est livrée.

- [ ] **Ouvrir la roue au clavier seul** — Code · `pax` · 1 j · P2 <!-- p1-roue-clavier -->  
  Limite notée dans la spec 002 : les pays ne sont pas atteignables avec Tab.
- [ ] **Tests de la roue dans un vrai navigateur** — Code · `pax` · 1 j · P2 <!-- p1-roue-tests -->  
  Spec 002, critères 7 à 9 : souris, bords, Échap, glisser, appui long.
- [ ] **Essayer la roue sur tablette ou téléphone** — Terrain · `pax` · 0,2 j · P3 <!-- p1-roue-tablette -->  
  Appui long, et le relâchement ne ferme pas la roue.

## 2. Territoires

Ensuite · environ 2,5 j · **Fini quand** : les conquêtes suivent la géographie.

- [ ] **Spec : voisinage des territoires** — Cahier des charges · `pax` · 0,5 j · P2 <!-- p2-spec-voisinage -->  
  Aujourd'hui le choix des territoires proposés au modèle n'est pas géographique (limite de la spec 001). À valider par Thibault avant le code.
- [ ] **Proposer seulement des territoires voisins du front** — Code · `pax` · 2 j · P3 <!-- p2-voisinage -->  
  Après validation de la spec.
