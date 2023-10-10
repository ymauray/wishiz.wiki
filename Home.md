__Authentification__
* Firebase Auth, authentification anonyme.

__Création d'une liste__
* Demander un libellé, ainsi qu'un mot de passe pour la récupération du marqueur de propriété.
* Génération d'une clé publique et d'une clé privée.
* Générer un code aléatoire de 5 caractères.
* Utiliser le code comme clé d'accès au secure storage, et y enregistrer la clé privée, la clé publique, et le marqueur de propriété.
* Utiliser le code comme identifiant de la liste sur Firebase Realtime Database
* Crypter et enregistrer le libellé et le mot de passe dans liste sur Firebase Realtime Database
* Afficher un code QR pour récupérer et partager le code et la clé privée de la liste

__Ajouter une liste existante__
* Scanner le code QR, et en déduire le code et la clé privée.
* Vérifier l'existence de la liste sur Firebase Realtime Database
* Dériver la clé publique
* Si besoin de récupérer le marqueur de propriété :
  * demander le mot de passe
  * valider le mot de passe
* Utiliser le code comme clé d'accès au secure storage, et y enregistrer la clé privée, la clé publique, et le marqueur de propriété.

__Afficher les listes disponibles__
* Parcourir le secure storage pour obtenir les codes des listes et les clés privées
* Récupérer les libellés sur Firebase Realtime Database
* Décrypter les libellés avec les clés privées
* Afficher les libellés

__Afficher les éléments d'une liste__
* Récupérer la clé privée et la clé publique dans le secure storage à partir du code de la liste
* Récupérer les éléments de la liste depuis Firebase Realtime Database
* Décrypter les éléments avec la clé privée
* Afficher les éléments

__Ajouter un élément dans la liste__
* Seulement si le marqueur de propriété est présent
* Saisir les informations
* Crypter les informations avec la clé privée
* Ajouter les informations cryptées dans Firebase Realtime Database

__Réserver un élément__
* Seulement si le marqueur de propriété n'est pas présent
* Crypter les données de l'élément avec la clé publique
* Mettre à jour l'élément crypté sur Firebase Realtime Database
