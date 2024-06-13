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