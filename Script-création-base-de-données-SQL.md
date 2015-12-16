#------------------------------------------------------------
#        Script MySQL.
#------------------------------------------------------------


#------------------------------------------------------------
# Table: Etudiant
#------------------------------------------------------------

CREATE TABLE Etudiant(
        id                  Int NOT NULL ,
        nom                 Varchar (25) ,
        prenom              Varchar (25) ,
        dateNaissance       Date ,
        listeDiffusion      Bool ,
        demandeEmail        Bool ,
        idEtud              Int ,
        idEtud_InfoEtudiant Int ,
        idEtud_Passage      Int ,
        PRIMARY KEY (id )
)ENGINE=InnoDB;


#------------------------------------------------------------
# Table: Passage
#------------------------------------------------------------

CREATE TABLE Passage(
        idEtud      Int NOT NULL ,
        anneeEntre  Year ,
        anneeSortie Year ,
        cursus      Varchar (25) ,
        PRIMARY KEY (idEtud )
)ENGINE=InnoDB;


#------------------------------------------------------------
# Table: InfoEtudiant
#------------------------------------------------------------

CREATE TABLE InfoEtudiant(
        idEtud  Int NOT NULL ,
        adresse Varchar (50) ,
        cp      Varchar (5) ,
        ville   Varchar (35) ,
        fixe    Varchar (25) ,
        mobile  Varchar (25) ,
        mail    Varchar (50) ,
        id      Int ,
        PRIMARY KEY (idEtud )
)ENGINE=InnoDB;


#------------------------------------------------------------
# Table: PoursuiteEtudes
#------------------------------------------------------------

CREATE TABLE PoursuiteEtudes(
        idEtud         Int NOT NULL ,
        formation      Varchar (25) ,
        anneeFormation Year ,
        discipline     Varchar (35) ,
        id             Int ,
        PRIMARY KEY (idEtud )
)ENGINE=InnoDB;


#------------------------------------------------------------
# Table: ParcoursPro
#------------------------------------------------------------

CREATE TABLE ParcoursPro(
        idEtud          Int NOT NULL ,
        occupEmploi     Bool ,
        emploi          Varchar (35) ,
        typeContrat     Varchar (25) ,
        entreprise      Varchar (35) ,
        adresse         Varchar (50) ,
        secteurActivite Varchar (35) ,
        id              Int ,
        PRIMARY KEY (idEtud )
)ENGINE=InnoDB;


#------------------------------------------------------------
# Table: Compte
#------------------------------------------------------------

CREATE TABLE Compte(
        idEtud   Int NOT NULL ,
        login    Varchar (25) ,
        password Varchar (25) ,
        statut   Varchar (25) ,
        id       Int ,
        PRIMARY KEY (idEtud )
)ENGINE=InnoDB;

ALTER TABLE Etudiant ADD CONSTRAINT FK_Etudiant_idEtud FOREIGN KEY (idEtud) REFERENCES Compte(idEtud);
ALTER TABLE Etudiant ADD CONSTRAINT FK_Etudiant_idEtud_InfoEtudiant FOREIGN KEY (idEtud_InfoEtudiant) REFERENCES InfoEtudiant(idEtud);
ALTER TABLE Etudiant ADD CONSTRAINT FK_Etudiant_idEtud_Passage FOREIGN KEY (idEtud_Passage) REFERENCES Passage(idEtud);
ALTER TABLE InfoEtudiant ADD CONSTRAINT FK_InfoEtudiant_id FOREIGN KEY (id) REFERENCES Etudiant(id);
ALTER TABLE PoursuiteEtudes ADD CONSTRAINT FK_PoursuiteEtudes_id FOREIGN KEY (id) REFERENCES Etudiant(id);
ALTER TABLE ParcoursPro ADD CONSTRAINT FK_ParcoursPro_id FOREIGN KEY (id) REFERENCES Etudiant(id);
ALTER TABLE Compte ADD CONSTRAINT FK_Compte_id FOREIGN KEY (id) REFERENCES Etudiant(id);
