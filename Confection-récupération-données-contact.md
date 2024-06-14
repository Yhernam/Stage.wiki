### Récupération formulaire contact

## Etape 1 : Créer la table dans la base de données : 

``` sql
CREATE TABLE contacts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    prenom VARCHAR(100) NOT NULL,
    nom VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL,
    tel VARCHAR(15) NOT NULL,
    formation INT NOT NULL,
    SoldeCPF DECIMAL(10, 2) NOT NULL,
    DRappel DATE NOT NULL,
    HRappel TIME NOT NULL,
    msg TEXT NOT NULL,
    date_enregistrement TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Etape 2 : Ecrire le script PHP pour traiter le formulaire : 

Créer un fichier PHP `contact.php`, pour traiter les données du formulaire.

``` php
<?php
$host = 'localhost';
$dbname = 'nkformation';
$dbusername = 'root';
$dbpassword = '';

try {
    $pdo = new PDO("mysql:host=$host;dbname=$dbname;charset=utf8", $dbusername, $dbpassword);
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
} catch (PDOException $e) {
    die("Erreur de connexion : " . $e->getMessage());
}

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $prenom = $_POST['prenom'];
    $nom = $_POST['nom'];
    $email = $_POST['email'];
    $tel = $_POST['tel'];
    $formation = $_POST['formation'];
    $SoldeCPF = $_POST['SoldeCPF'];
    $DRappel = $_POST['DRappel'];
    $HRappel = $_POST['HRappel'];
    $msg = $_POST['msg'];

    $sql = "INSERT INTO contacts (prenom, nom, email, tel, formation, SoldeCPF, DRappel, HRappel, msg) VALUES (:prenom, :nom, :email, :tel, :formation, :SoldeCPF, :DRappel, :HRappel, :msg)";
    $stmt = $pdo->prepare($sql);

    $stmt->execute([
        ':prenom' => $prenom,
        ':nom' => $nom,
        ':email' => $email,
        ':tel' => $tel,
        ':formation' => $formation,
        ':SoldeCPF' => $SoldeCPF,
        ':DRappel' => $DRappel,
        ':HRappel' => $HRappel,
        ':msg' => $msg
    ]);

    echo "Données enregistrées avec succès.";
} else {
    echo "Méthode HTTP non autorisée.";
}
?>
```

## Etape 3 : Ajouter le Javascript pour envoyer les données du formulaire : 

Ajouter un script Javascript à `contact.html` pour envoyer les données du formulaire à `contact.php`.

``` html
<script>
        function submitForm() {
            var formData = new FormData(document.getElementById('contactForm'));

            fetch('submit_contact.php', {
                method: 'POST',
                body: formData
            })
            .then(response => response.text())
            .then(data => {
                alert(data);
                document.getElementById('contactForm').reset();
            })
            .catch(error => {
                console.error('Erreur:', error);
            });
        }
    </script>
```

### Ajuster le form afin qu'il corresponde au code.

``` html
<form id="contactForm" class="container">
                <h3 class="title-text animate__animated animate__jello">Ecrivez-nous</h3>
                <div class="form-row row">
                    <div class="form-group col-md-6 mb-3">
                        <label for="prenom">Prénom :</label>
                        <input type="text" name="prenom" id="prenom" class="form-control case" required value>
                    </div>
                    <div class="form-group col-md-6 mb-3">
                        <label for="nom">Nom :</label>
                        <input type="text" name="nom" id="nom" class="form-control case" required value>
                    </div>
                </div>
                <div class="form-row row">
                    <div class="form-group col-md-6 mb-3">
                        <label for="email">Email :</label>
                        <input type="email" name="email" id="email" class="form-control case" required value>
                    </div>
                    <div class="form-group col-md-6 mb-3">
                        <label for="tel">Télephone :</label>
                        <input type="tel" name="tel" id="tel" class="form-control case" required value>
                    </div>
                </div>
                <div class="form-row row">
                    <div class="form-group col-md-6 mb-3">
                        <label for="formation">Formation :</label>
                        <select class="form-select case" name="formation" id="formation" aria-label="Default select example">
                            <option selected>...</option>
                            <option value="1">1</option>
                            <option value="2">2</option>
                            <option value="3">3</option>
                          </select>
                    </div>
                    <div class="form-group col-md-6 mb-3">
                        <label for="SoldeCPF">Solde CPF :</label>
                        <input type="number" name="SoldeCPF" id="SoldeCPF" class="form-control case" required value>
                    </div>
                </div>
                <!-- à voir si possiblité de retiré les deux partie date et heure du rappel car inutile (recontacté sous 30min + cela se refera par mail/message donc inutile de spécifier un RDV pour cela) -->
                <div class="form-row row">
                    <div class="form-group col-md-6 mb-3">
                        <label for="DRappel">Date du Rappel :</label>
                        <input type="date" name="DRappel" id="DRappel" class="form-control case" required value>
                    </div>
                    <div class="form-group col-md-6 mb-3">
                        <label for="HRappel">Heure du Rappel :</label>
                        <input type="time" name="HRappel" id="HRappel" class="form-control case" required value>
                    </div>
                </div>
                <div class="row justify-content-center">
                    <div class="form-group col-md-8 mb-3">
                        <label for="msg">Message :</label>
                        <textarea name="msg" id="msg" class="form-control case" required></textarea>
                    </div>
                </div>
                <div class="row justify-content-center">
                    <div class="col-md-4 text-center bouton_send">
                        <button type="submit" class="btn btn-lg btn-outline-dark" onclick="submitForm()">Envoyer</button>
                    </div>
                </div>
            </form>
```