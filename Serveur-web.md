## Comment l'avons-nous créé et pourquoi ? : 

<p>Création d'un conteneur pour chaque site web.
Nous avons choisi de conserver le même Docker file pour créer chaque serveur apache de même structure pour chaque ( on a ajouter un ligne pour créer la directory "site" pour que le site par défaut s'y trouve.
</p>
<p>
En plus de cela, nous avons créé un volume partagé entre notre vps et le conteneur lorsque celui-ci est créé.
Les documents se trouvant dans le fichier partagé se retrouve donc dans un dossier "Admin-Reseau" et il faut donc bouger le dossier idoine (selon la page web) dans le volume.
Pour mettre les dossiers dans ce volume, nous devons effectuer un pull depuis notre github et copier les éléments dans le volume. (Il est possible de faire en sorte que les fichiers soient directement envoyé depuis le github partagé sur le vps mais n'a pas encore été réalisé (sera fait si nous en avons le temps)).
</p>
<p>

</p>

## Ports pour les conteneurs : 

<ul>
<li>Site vitrine : PORT 81</li>
<li>Site intranet : PORT 82</li>
<li>Site business : PORT 83</li>
</ul>