# Utiliser une image Nginx légère
FROM nginx:alpine

# Installer curl pour les vérifications de santé
RUN apk add --no-cache curl

# Copier les fichiers du frontend
COPY . /usr/share/nginx/html

# Copier la configuration Nginx
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Exposer le port 80
EXPOSE 80

# Vérification de santé
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost/ || exit 1

# Démarrer Nginx
CMD ["nginx", "-g", "daemon off;"]
