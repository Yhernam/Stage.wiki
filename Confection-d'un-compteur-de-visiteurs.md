# Création d'un compteur de visiteurs du site

## Etape 1 : Configurer la base de données

### Créer une table pour stocker le compteur des visiteurs.

``` sql
CREATE TABLE visitors (
 id INT AUTO_INCREMENT PRIMARY KEY,
 count INT NOT FULL
);
```

### Initialiser le compteur à 0.

``` sql
INSERT INTO visitors (count) VALUES (0);
```

## Etape 2 : Mettre à jour le compteur de visiteurs

### Créer un script PHP pour mettre à jour le compteur.

Créer un fichier appelé `maj_compteur.php`.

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

sql = "UPDATE visitors SET count = count + 1 WHERE id = 1";
$stmt = $pdo->prepare($sql);
$stmt->execute();
?>
```

### Inclure ce script dans `index.html`.

Utiliser une requête AJAX pour appeler `maj_compteur.php` chaque fois que `index.html` est chargé.

``` html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Page d'accueil</title>
</head>
<body>
    <!-- Le contenu de page -->

    <script>
        (function() {
            var xhr = new XMLHttpRequest();
            xhr.open("GET", "maj_compteur.php", true);
            xhr.send();
        })();
    </script>
</body>
</html>
```

## Etape 3 : Afficher le compteur `admin.html`

### Créer un script PHP pour récupérer le compteur de visiteurs.

Créer un fichier appelé `compteur.php`.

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

$sql = "SELECT count FROM visitors WHERE id = 1";
$stmt = $pdo->prepare($sql);
$stmt->execute();
$result = $stmt->fetch(PDO::FETCH_ASSOC);

echo $result['count'];
?>
```

### Inclure ce script dans `admin.html` pour afficher le nombre de visiteurs.

``` html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Tableau de bord Admin</title>
</head>
<body>
    <div class="container">
        <h2 class="mt-5">Tableau de bord Admin</h2>
        <p>Nombre total de visiteurs : 
            <span id="visitor-count"></span>
        </p>
    </div>

    <script>
        (function() {
            var xhr = new XMLHttpRequest();
            xhr.open("GET", "get_counter.php", true);
            xhr.onreadystatechange = function () {
                if (xhr.readyState == 4 && xhr.status == 200) {
                    document.getElementById("visitor-count").innerText = xhr.responseText;
                }
            };
            xhr.send();
        })();
    </script>
</body>
</html>
```
