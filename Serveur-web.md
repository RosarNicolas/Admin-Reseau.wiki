Tentative de mise en place avec nginx.

Création sur ma session "nicolas" sur mon vps d'un Docker file contenant:
(DocWeb est un dossier que j'ai créé dans "/home/nicolas")
<p><code>
 FROM nginx:latest

 WORKDIR /DocWeb

 COPY index.html /usr/share/nginx/html
 COPY linux.png /usr/share/nginx/html

 EXPOSE 80 443     

 CMD ["nginx", "-g", "daemon off;"]<c/ode></p>


Création d'une image à partir du Dockerfile créé précédemment : 
<p><code>sudo docker build /home/nicolas/DocWeb -t web1 .</code></p>
"web1" = nom choisit.


Création conteneur nginx:
<p><code>sudo docker container run -d -p 80:80 --name test nginx</code></p>
Nginx accessible via l'ip du vps:
<code>54.37.65.113</code>

Les pages web du site se trouvent dans "/usr/share/nginx/html"
