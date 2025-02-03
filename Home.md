### 📌 **Étapes pour ajouter le Wiki sur GitHub**  
1. **Accéder au dépôt** : [[Jadj22/gestionnaire_incident](https://github.com/Jadj22/gestionnaire_incident.git)](https://github.com/Jadj22/gestionnaire_incident.git)  
2. **Aller dans l’onglet "Wiki"**  
3. **Cliquer sur "Créer la première page"**  
4. **Copier-coller le contenu ci-dessous**  

---

### 📝 **Wiki : Page d’Accueil (`Home.md`)**  

```markdown
# Gestionnaire d'Incidents 🚀  
Bienvenue sur le Wiki du projet **Gestionnaire d'Incidents**. Ce projet, développé avec **Flask**, permet de gérer et suivre des incidents signalés.  

## 📌 Objectif  
L’application permet de :  
✅ Créer et suivre des incidents  
✅ Assigner des incidents aux techniciens  
✅ Mettre à jour le statut des incidents  
✅ Recevoir des notifications en cas de mise à jour  

---

## 📖 Table des matières  
1. [Installation](Installation) 🔧  
2. [Utilisation](Utilisation) 🖥  
3. [Documentation API](API) 🌐  
4. [Contribution](Contribution) 🤝  

---

## 🛠 Technologies utilisées  
Le projet utilise les technologies suivantes :  
- **Flask** : Framework web  
- **Flask-SQLAlchemy** : ORM pour gérer la base de données  
- **psycopg2-binary** : Connecteur PostgreSQL  
- **python-dotenv** : Gestion des variables d’environnement  
- **Werkzeug** : Sécurisation des mots de passe  

---

## 🔗 Liens utiles  
- 🔹 [Dépôt GitHub](https://github.com/Jadj22/gestionnaire_incident)  
- 🔹 [Guide d’installation](Installation)  
- 🔹 [Endpoints API](API)  
```

---

### 📝 **Wiki : Page Installation (`Installation.md`)**  

```markdown
# Installation 🔧  

## 1️⃣ Prérequis  
Avant de commencer, assure-toi d’avoir :  
- **Python 3.x** installé  
- **PostgreSQL** configuré  

## 2️⃣ Cloner le dépôt  
```bash
git clone https://github.com/Jadj22/gestionnaire_incident.git
cd gestionnaire_incident
```

## 3️⃣ Créer un environnement virtuel  
```bash
python -m venv venv
```

## 4️⃣ Activer l’environnement  
Sur **Windows** :  
```bash
venv\Scripts\activate
```
Sur **Mac/Linux** :  
```bash
source venv/bin/activate
```

## 5️⃣ Installer les dépendances  
```bash
pip install -r requirements.txt
```

## 6️⃣ Configurer la base de données  
Crée un fichier **.env** avec les informations suivantes :  
```ini
DATABASE_URL=postgresql://username:password@localhost:5432/gestion_incidents
SECRET_KEY=your_secret_key
```

## 7️⃣ Lancer l’application  
```bash
flask run
```
L’application est maintenant accessible sur **http://127.0.0.1:5000/** 🎉  
```

---

### 📝 **Wiki : Page Utilisation (`Utilisation.md`)**  

```markdown
# Utilisation 🖥  

Une fois l’application installée, voici comment l’utiliser :  

## 1️⃣ Lancer l’application  
```bash
flask run
```
Accéder à l’application sur **http://127.0.0.1:5000/**  

## 2️⃣ Créer un incident  
- Remplir le formulaire de déclaration d’incident  
- Sélectionner un niveau de priorité  
- Cliquer sur "Envoyer"  

## 3️⃣ Modifier un incident  
- Accéder à la liste des incidents  
- Cliquer sur "Modifier" pour mettre à jour le statut  

## 4️⃣ Supprimer un incident  
- Sélectionner l’incident à supprimer  
- Cliquer sur "Supprimer"  
```

---

### 📝 **Wiki : Documentation API (`API.md`)**  

```markdown
# API Gestionnaire d'Incidents 🌐  

## 🔹 Liste des endpoints  
| Méthode | Endpoint          | Description |
|---------|------------------|-------------|
| `GET`   | `/incidents`      | Récupérer tous les incidents |
| `POST`  | `/incidents`      | Créer un nouvel incident |
| `GET`   | `/incidents/{id}` | Récupérer un incident par ID |
| `PUT`   | `/incidents/{id}` | Mettre à jour un incident |
| `DELETE`| `/incidents/{id}` | Supprimer un incident |

## 📌 Exemple de requête  
Créer un incident avec **Postman** ou **cURL** :  
```bash
curl -X POST http://127.0.0.1:5000/incidents \
     -H "Content-Type: application/json" \
     -d '{"titre": "Bug critique", "description": "Impossible d\'accéder au tableau de bord"}'
```
```

---

### 📝 **Wiki : Contribution (`Contribution.md`)**  

```markdown
# Contribution 🤝  

## 💡 Comment contribuer ?  
1. **Forker** le projet  
2. **Créer une branche**  
   ```bash
   git checkout -b feature-nouvelle-fonctionnalite
   ```
3. **Faire des commits clairs**  
   ```bash
   git commit -m "Ajout de la fonctionnalité X"
   ```
4. **Pousser les modifications**  
   ```bash
   git push origin feature-nouvelle-fonctionnalite
   ```
5. **Créer une Pull Request**  

## 🔹 Règles de contribution  
✅ Suivre les bonnes pratiques de développement  
✅ Écrire des messages de commit clairs  
✅ Tester le code avant soumission  

Merci pour votre contribution ! 🚀  
