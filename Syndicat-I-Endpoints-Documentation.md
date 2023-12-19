### Gestion des Appartements

**POST /apartments/add**: Créer un nouvel appartement.

**PATCH /apartments/update**: Modifier les détails d'un appartement.

**DELETE /apartments/delete** : Supprimer un appartement.

**GET /apartments**: Obtenir la liste de tous les appartements.

**GET /apartments/:apartmentId**: Obtenir les détails d'un appartement par ID.

### Gestion des Paiements Mensuels

**POST /payments/add** : Créer un nouveau paiement mensuel.

**PATCH /payments/update**: Modifier les détails d'un paiement mensuel.

**GET /payments**: Obtenir la liste de tous les paiements mensuels.

**GET /payments/:paymentId**: Obtenir les détails d'un paiement mensuel par ID.

**GET /payments/by-apartment/:apartmentId**: Obtenir les paiements d'un appartement spécifique.

**GET /payments/by-client/:clientId**: Obtenir les paiements d'un client spécifique.

### Gestion de l'Authentification

**POST /auth/register**: Enregistrement d'un nouvel utilisateur.

**POST /auth/login**: Authentification de l'utilisateur.

**POST /auth/logout**: Déconnexion de l'utilisateur.