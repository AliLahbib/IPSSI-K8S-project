FROM node:alpine

# Évite que react-scripts quitte quand stdin est fermé dans le conteneur
ENV CI=true

# Derrière l'Ingress (port 80), le WebSocket doit utiliser le port de la page
ENV WDS_SOCKET_PORT=0

WORKDIR /app

COPY package.json ./
RUN npm install

COPY . .

CMD ["npm", "start"]
