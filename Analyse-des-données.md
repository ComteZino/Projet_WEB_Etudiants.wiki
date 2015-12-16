`Etudiant(id,nom,prenom,dateNaissance,listeDiffusion,demandeEmail)`
`id clef primaire`

`Passage(idEtud,anneeEntre,anneeSortie,cursus)`
`idEtud clef primaire / clef étrangère`

`InfoEtudiant(idEtud,adresse,cp,ville,fixe,mobile,mail)`
`idEtud clef primaire / clef étrangère`

`PoursuiteEtudes(idEtud,formation,anneeFormation,discipline)`
`idEtud clef primaire / clef étrangère`

`ParcoursPro(idEtud,occupEmploi,emploi,typeContrat,entreprise,adresse,secteurActivite)`
`idEtud clef primaire / clef étrangère`

`Compte(idEtud, login, password, statut)`
`idEtud clef primaire / clef étrangère`