====== Projet ISANUM ======

===== Architecture =====
  * Moodle : http://10.3.16.151:8081
  * Wiki (DokuWiki) : http://10.3.16.151:8082
  * Base de données : MariaDB 11.2

===== Déploiement =====
  - Cloner / copier le docker-compose.yaml
  - docker compose up -d
  - Accéder aux services via les ports

===== Problèmes rencontrés =====
  * Proxy université : http://cache.univ-pau.fr:3128
  * Port interne de Moodle : 8080