`Etudiant(id,nom,prenom,dateNaissance,listeDiffusion,demandeEmail)`
`id clef primaire`
https://github.com/ComteZino/Projet_WEB_Etudiants/wiki/Analyse-des-donn%C3%A9es/_edit#
`Passage(idEtud,anneeEntre,anneeSortie,cursus)`
`idEtud clef primaire / clef étrangère`

`InfoEtudiant(idEtud,adresse,cp,ville,fixe,mobile,mail)`
`idEtud clef primaire / clef étrangère`

`PoursuiteEtudes(idEtud,formation,annee,discipline)`
`idEtud clef primaire / clef étrangère`

`ParcoursPro(idEtud,occupEmploi,emploi,typeContrat,entreprise,adresse,secteurActivite)`
`idEtud clef primaire / clef étrangère`