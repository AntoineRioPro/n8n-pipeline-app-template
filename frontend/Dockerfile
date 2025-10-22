# Utilise une image Nginx très légère
FROM nginx:alpine

ARG API_URL

# Copie le contenu de notre dossier local vers le dossier web du serveur Nginx
COPY ./public_html /usr/share/nginx/html

# On remplace le placeholder par la valeur de la variable d'environnement
# Le `|` est utilisé comme délimiteur pour sed pour éviter les conflits avec les `/` des URLs
RUN sed -i "s|{{API_URL_PLACEHOLDER}}|${API_URL}|g" /usr/share/nginx/html/index.html