Tentative de mise en place avec nginx.

Création sur ma session "nicolas" sur mon vps d'un Docker file contenant:
<p><code>FROM nginx:latest

 COPY index.html /usr/share/nginx/html
 COPY linux.png /usr/share/nginx/html

 EXPOSE 80 443     

 CMD ["nginx", "-g", "daemon off;"]<c/ode></p>

(Phase suivante non réussie)

Création d'une image à partir du Dockerfile créé précédemment : 
<p><code>docker image build --tag $DOCKERID/linux_tweet_app:1.0 .</code></p>
--tag ==> donner un nom à l'image
le "." à la fin spécifie à docker de créer dans la directory courante.