🚀 Déploiement d'une infrastructure Matrix complète avec SSO

Guide complet pour mettre en place une messagerie interne sécurisée basée sur Matrix, sans fédération, avec authentification centralisée.

Stack retenue :

Synapse – serveur Matrix

Element – client web

Keycloak – fournisseur d'identité (SSO)

Matrix Authentication Service (MAS) – authentification OAuth2/OIDC

HAProxy – reverse proxy avec Let's Encrypt

Au programme :
✅ Installation conteneurisée (Docker Compose)
✅ Délégation OAuth2 vers MAS
✅ Protection fail2ban pour Keycloak
✅ Bonus : appels vocaux & vidéo avec LiveKit + lk-jwt-service

Le tout pensé pour être modulaire, scalable et reproductible sur 2 VMs.

📖 [La documentation](./Matrix-MAS-Keycloak.md)
