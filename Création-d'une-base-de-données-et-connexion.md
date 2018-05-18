## Se connecter au serveur MySQL

### Récupérer l'image Docker MySQL :
    docker pull mysql/mysql-server:latest

### Déployer le container : 
    docker run --name=mysql101 -d --restart on-failure:5 mysql/mysql-server:latest

### Vérifier que le container tourne bien :
    docker ps 

### Un mot de passe pour la db à été créé aléatoirement, récupérer ce mdp :
    docker logs mysql101 

### Se logger dans le serveur "containerisé" : 
    docker exec -it mysql101 mysql -uroot -p
**....et entrer le password récupéré dans les logs (étape précédente)**

### Modifier le mot de passe :
    ALTER USER 'root'@'localhost' IDENTIFIED BY 'new_password';
⚠️ Attention à ne pas oublie le point-virgule !! Nous sommes dans mySQL ⚠️ 

### Se déconnecter pour tester le nouveau mot de passe :
    exit

### Vérifier le mot de passe :
    docker exec -it mysql101 mysql -uroot -p 
    -> new_password 



## CREER LA DB 

### Créer la db (en évitant l'erreur si une db du même nom existe déjà) :
    create database if not exists admini;
    create database if not exists shop;

### On peut voir la liste des db avec la commande :
    show databases;

### Pour voir quelle database est en cours d'utilisation :
    select database();
**retourne NULL si aucune db n'est sélectionnée**

### Selectionner une db :
    use DB_NAME;

### Vérifier qu'on est dans la bonne db :
    select database();
**retourne le nom de la db sélectionnée**

## BACKUP LA DB 
⚠️ error à vérifier ⚠️ <br>
    mysqldump docker_project > docker_project_backup.sql

## CREER LES TABLES
    dans la database "admini"
    create table user(
    NOM varchar(20) not null,
    PRENOM varchar(10) not null,
    CLASSE char(4) not null,
    primary key (NOM,PRENOM,CLASSE));

    dans la database "shop"
    create table products(
    ID int not null auto_increment,
    NOM varchar(40) not null,
    DESCRIPTION varchar(100) not null,
    PRIX float(8,2) not null,
    QUANTITE int not null,
    primary key (ID));

    create table sellers(
    ID int not null auto_increment,
    NOM varchar(40) not null,
    PRENOM varchar(10) not null,
    BIRTHDATE date not null,
    ADDRESS varchar(300) not null,
    KEEPERS boolean not null,
    primary key (ID));

## INSERER LES DONNEES
    dans "admini"
    insert into user values("PERSYN", "Loic", "2TL1");
    insert into user values("VANKEERBERGHEN", "Jordan", "2TL1");
    insert into user values("ROSAR", "Nicolas", "2TL1");

    dans "shop"
    insert into products (NOM, DESCRIPTION, PRIX, QUANTITE) values ("Baril Kapla 200 pieces bois", "Kapla est un jeu de construction en pin des Landes destine a des enfants de 3 ans et plus.", 39.99, 53);
    insert into products (NOM, DESCRIPTION, PRIX, QUANTITE) values ("Jeu de Mikado en bois", "Grand traditionnel des jeux en bois, le Mikado.", 3.99, 33);
    insert into products (NOM, DESCRIPTION, PRIX, QUANTITE) values ("Maisonnette Bois Summer Lodge", "Disponible uniquement chez Toys R Us.", 169.99, 15);

    insert into sellers (NOM, PRENOM, BIRTHDATE, ADDRESS, KEEPERS) values ("Dupont", "Martin", '1998-07-24', "Rue Arsenal 32, 6044 Roux", true);
    insert into sellers (NOM, PRENOM, BIRTHDATE, ADDRESS, KEEPERS) values ("Sournac", "Nicolas", '1995-09-21',"Rue Beauchamp 32, 6041 Jumet", true);
    insert into sellers (NOM, PRENOM, BIRTHDATE, ADDRESS, KEEPERS) values ("Robin", "Muriel", '1969-08-04', "Rue Boulvin 11, 1348 LLN", false);
    insert into sellers (NOM, PRENOM, BIRTHDATE, ADDRESS, KEEPERS) values ("Adam", "Pierre", '1955-06-12', "Chaussée de Fleurus 631, 6041 Jumet", false);

## VERIFIER LES DONNEES
     dans "admin"
     select * from user;

     dans "shop"
     select * from products;
     select * from sellers;

## SE CONNECTER A LA DB

    docker exec -it mysql101 mysql -uroot -p

On peut récupérer le mot de passe du root avec : 

    sudo docker logs mysql101 2>&1 | grep GENERATED

## Sélectionner la database à utiliser :
    use DB_NAME

**S'amuser avec les requêtes ...** 😎 

<br>

## MODIFICATION IMPORTANTE :
Il est nécessaire d'aller dans le conteneur base de données pour modifier le fichier de config "/etc/my.cnf"<br>
La ligne "default-authentication-plugin=mysql_native_password" doit être décommentée.


