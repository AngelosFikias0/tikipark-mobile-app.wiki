Για τη χρήση του XAMPP θα χρειαστεί είσοδος της κατάλληλης διεύθυνσης IP (δηλαδή της τοπικής διεύθυνσης του εκάστοτε χρήστη). Για λόγους ασφάλειας αλλά και για την πιο εύκολη χρήση του git καλό θα ήταν να αντικατασταθεί η τοπική διεύθυνση IP με μια μεταβλητή στο `build.gradle`.

# 1. Επεξεργασία του αρχείου local.properies 
Αφότου ανοίξουμε το Android Studio project, θα βρούμε μέσα στο φάκελο `Gradle Scripts` το αρχείο `local.properties`. Μέσα σε αυτό το αρχείο μπορούμε να ορίσουμε μια μεταβλητή με τιμή την τοπική διεύθυνση IP.
![local properties file](https://github.com/AngelosFikias0/TikiPark/blob/php-test/WikiImages/local_properties.png) <br>

# 2. Επεξεργασία του αρχείου build.gradle (app)
 Έπειτα θα ανοίξουμε το αρχείο `build.gradle(Module:app)` και θα γράψουμε τον παρακάτω κώδικα μέσα στα άγκιστρα του `android`.
 ![build gradle properties](https://github.com/AngelosFikias0/TikiPark/blob/php-test/WikiImages/build_gradle_properties.png) <br>

 Προχωρώντας λίγο παρακάτω, θα γράψουμε τον παρακάτω κώδικα μέσα στα άγκιστρα του `buildTypes`.
 ![build gradle fields](https://github.com/AngelosFikias0/TikiPark/blob/php-test/WikiImages/build_gradle_field.png) <br>

 # 3. Χρήση των πεδίων στον κώδικα Java
 Το πεδίο που ορίσαμε (και όποιο άλλο πεδίο μπορεί να έχετε ορίσει) μπορεί να χρησιμοποιηθεί στην Java με τον εξής τρόπο.
 ![gradle fields usage](https://github.com/AngelosFikias0/TikiPark/blob/php-test/WikiImages/gradle_field_usage.png) <br>
