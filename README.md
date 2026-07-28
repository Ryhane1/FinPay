# 💳 FinPay - Plateforme de Gestion des Paiements Électroniques

FinPay est une application Java permettant de centraliser, sécuriser et suivre les paiements électroniques entre des clients, des prestataires de services et la plateforme FinPay.

Ce projet a été réalisé dans le cadre d'un mini-projet de développement Java en mettant en œuvre les concepts de programmation orientée objet, JDBC, Maven, génération de documents PDF/Excel et tests unitaires.

---

# 📖 Contexte

Dans le contexte marocain, **FinPay** peut être utilisée par des cliniques, écoles, cabinets juridiques ou entreprises de services afin de gérer leurs paiements numériques.

### Exemple d'utilisation

Une clinique privée crée une facture de **500 MAD** pour un patient.

Après paiement via FinPay, l'application :

* enregistre le paiement ;
* calcule automatiquement une commission de **2 %** ;
* met à jour le statut de la facture ;
* conserve l'historique de la transaction.

Les prestataires peuvent ainsi :

* suivre les factures payées et impayées ;
* consulter les paiements reçus ;
* connaître les montants réellement perçus.

L'administrateur de FinPay peut suivre :

* les commissions générées ;
* le volume des transactions ;
* les statistiques financières globales.

---

# 🚀 Fonctionnalités

## 👤 Gestion des clients

* Ajouter un client
* Modifier un client
* Supprimer un client
* Lister les clients
* Rechercher un client

---

## 🏢 Gestion des prestataires

* Ajouter un prestataire
* Modifier un prestataire
* Supprimer un prestataire
* Lister les prestataires
* Rechercher un prestataire

---

## 🧾 Gestion des factures

* Créer une facture
* Modifier une facture
* Supprimer une facture
* Lister les factures
* Filtrer par statut
* Filtrer par prestataire

---

## 💰 Gestion des paiements

* Enregistrer un paiement
* Modifier un paiement
* Lister les paiements
* Gestion des paiements partiels
* Mise à jour automatique du statut des factures

---

## 💵 Gestion des commissions

Pour chaque paiement, FinPay applique automatiquement une commission de **2 %**.

Le montant net reversé au prestataire est calculé automatiquement.

---

## 📊 Statistiques

* Total des paiements
* Total des commissions
* Factures payées
* Factures en attente
* Chiffre d'affaires par prestataire

---

# 📄 Génération de documents

## Facture PDF

L'application génère automatiquement une facture PDF contenant :

* Titre FinPay
* Informations du client
* Informations du prestataire
* Date
* Montant total
* Commission
* Montant net
* Statut de la facture

Nom du fichier :

```text
facture_ID.pdf
```

---

## Reçu de paiement PDF

Après validation d'un paiement, un reçu est généré automatiquement.

Informations présentes :

* Numéro du paiement
* Numéro de facture
* Date
* Méthode de paiement
* Montant payé
* Reste à payer

Nom du fichier :

```text
recu_ID.pdf
```

---

# 📈 Exports Excel

## Factures d'un prestataire

Export des factures au format Excel avec les colonnes suivantes :

| ID | Date | Client | Montant | Statut |
| -- | ---- | ------ | ------- | ------ |

Calculs automatiques :

* Total facturé
* Total payé
* Total en attente

Nom du fichier :

```text
factures_prestataire_mois.xls
```

---

## Rapport financier global

Rapport destiné à l'administrateur.

| Prestataire | Nombre de factures | Total généré | Total commissions |
| ----------- | ------------------ | ------------ | ----------------- |

Les données sont regroupées grâce à des requêtes SQL utilisant `GROUP BY`.

Nom du fichier :

```text
rapport_global_mois.xls
```

---

## Factures impayées

Export des factures en attente.

| ID | Client | Date | Montant | Jours de retard |
| -- | ------ | ---- | ------- | --------------- |

Seules les factures ayant le statut **PENDING** sont exportées.

Nom du fichier :

```text
factures_impayees_mois.xls
```

---

# 🏗️ Architecture du projet

```text
src
├── main
│   ├── java
│   │   ├── model
│   │   ├── dao
│   │   ├── service
│   │   ├── util
│   │   ├── pdf
│   │   ├── excel
│   │   └── database
│   └── resources
└── test
    └── java
```

---

# 🗄️ Base de données

Le projet utilise une base de données relationnelle accessible via **JDBC**.

Les opérations CRUD sont réalisées avec des requêtes SQL.

Les connexions sont gérées avec **try-with-resources** afin d'assurer une fermeture automatique des ressources.

---

# 📐 Modélisation UML

Le projet est documenté avec les diagrammes suivants :

* Diagramme de classes
* Diagramme de cas d'utilisation
* Diagramme de séquence

---

# 📦 Gestion des dépendances

Le projet est construit avec **Apache Maven**.

Structure Maven :

```text
src/
 ├── main/
 │    ├── java
 │    └── resources
 └── test/
      └── java

pom.xml
```

Compilation :

```bash
mvn clean install
```

---

# 📚 Bibliothèques utilisées

* Java
* JDBC
* Maven
* JUnit 5
* Mockito
* Apache POI
* iText PDF
* MySQL Connector/J

---

# 🧪 Tests unitaires

Les tests sont réalisés avec **JUnit 5**.

## Calcul des commissions

Validation des cas suivants :

* Montant standard
* Montant égal à 0
* Montant élevé

---

## Statut des factures

Vérification des scénarios :

* Paiement complet → **PAID**
* Paiement partiel → **PENDING**
* Aucun paiement → **PENDING**

---

## Calcul des montants prestataire

Tests réalisés :

* Liste vide
* Une facture
* Plusieurs factures

---

## Génération des noms de fichiers

Formats vérifiés :

```text
facture_123.pdf
recu_456.pdf
rapport_012026.xls
```

---

# ▶️ Installation

Cloner le dépôt :

```bash
git clone https://github.com/votre-utilisateur/finpay.git
```

Accéder au projet :

```bash
cd finpay
```

Compiler :

```bash
mvn clean install
```

Exécuter l'application selon votre point d'entrée (par exemple `Main.java`) depuis votre IDE ou avec Maven si le projet est configuré pour cela.

