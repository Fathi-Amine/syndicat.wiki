### 1. Générer les images Docker :

**Backend**: `docker build -t backend-image` . (à exécuter dans le répertoire du backend)

**Frontend**: `docker build -t frontend-image` . (à exécuter dans le répertoire du frontend)

### 2. Créer un réseau Docker entre les deux images :

`docker network create syndicat-network`

### 3. Exécuter les images dans des conteneurs :

**Backend**: `docker run --network syndicat-network -p 5000:5000 backend-image`

**Frontend**: `docker run --network syndicat-network -p 3000:3000 frontend-image`

### 4. Accéder à l'application dans le navigateur:

http://localhost:3000 (Frontend)

http://localhost:5000/ (Backend)