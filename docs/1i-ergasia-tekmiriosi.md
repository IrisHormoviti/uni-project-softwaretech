# 1η Εργασία «Τεχνολογία Λογισμικού» 2026–2027 — Τεκμηρίωση ζητημάτων

> **Κατάσταση εγγράφου:** σκελετός (scaffold). Τα πεδία με `[ΣΥΜΠΛΗΡΩΣΤΕ]` και οι ενότητες «Διορθωμένος κώδικας» συμπληρώνονται κατά την επίλυση των ζητημάτων.

## 1. Στοιχεία παράδοσης

| Πεδίο | Τιμή |
|---|---|
| Φοιτητής/τρια | `[ΣΥΜΠΛΗΡΩΣΤΕ]` |
| Αριθμός μητρώου | `[ΣΥΜΠΛΗΡΩΣΤΕ]` |
| Λογαριασμός GitHub | `IrisHormoviti` |
| Δημόσιο fork | https://github.com/IrisHormoviti/uni-project-softwaretech |
| Αρχικό commit (SHA) | `a41f63f` (Initial commit του upstream) — baseline fork: `df0cde2` |
| Κλάδος εργασίας | `sonar-assignment` |
| Ημερομηνία παράδοσης | 11/12/2026 |

## 2. Περιβάλλον ανάπτυξης

| Εργαλείο | Έκδοση |
|---|---|
| JDK | OpenJDK 21.0.13.1+2 LTS (Temurin) |
| Maven | Apache Maven 3.10.2 |
| Λειτουργικό σύστημα | Linux (Fedora 45) |

Το `pom.xml` ορίζει `java.version=17`, άρα η ελάχιστη απαιτούμενη έκδοση Java είναι η **17**. Η τοπική έκδοση 21 είναι συμβατή και η μεταγλώττιση/πακετοποίηση επαληθεύτηκε επιτυχώς:

```bash
export JAVA_HOME="$HOME/.local/share/mise/installs/java/21.0.13.1+2.0.LTS"
mvn -B -DskipTests package
# BUILD SUCCESS
```

> Σημείωση: το Maven του συστήματος μπορεί να εκκινεί με άλλη προεπιλεγμένη JVM. Πριν από κάθε build ορίστε `JAVA_HOME` σε JDK 17 ή 21, ώστε να αποφεύγονται σφάλματα του Kotlin plugin (1.6.21) σε νεότερες JVM.

## 3. SonarCloud — ολοκλήρωση και έλεγχος

Έχουν προστεθεί:

- `sonar-project.properties` — ρυθμίσεις ανάλυσης (πηγές, binaries, exclusions).
- `.github/workflows/sonarcloud.yml` — build με JDK 17 και ανάλυση σε κάθε push/PR.

Βήματα που απομένουν (μία φορά):

- [ ] Δημιουργία λογαριασμού SonarCloud μέσω GitHub και εγκατάσταση της εφαρμογής SonarCloud στο GitHub (πρόσβαση μόνο στο `uni-project-softwaretech`).
- [ ] Δημιουργία project στο SonarCloud για το fork (`+` → *Analyze new project* → *Previous version* → *Create project*).
- [ ] Αντιγραφή του **Organization Key** και του **Project Key** από το SonarCloud και ενημέρωση του `sonar-project.properties`:
  - `sonar.organization=` `[ΣΥΜΠΛΗΡΩΣΤΕ]`
  - `sonar.projectKey=` `[ΣΥΜΠΛΗΡΩΣΤΕ]`
- [ ] Δημιουργία token στο SonarCloud (*My Account → Security → Generate Tokens*) και αποθήκευσή του ως GitHub secret:

  ```bash
  gh secret set SONAR_TOKEN --repo IrisHormoviti/uni-project-softwaretech
  ```

- [ ] Push του κλάδου `sonar-assignment` (ο workflow εκτελείται και σε push σε αυτόν τον κλάδο) ή άνοιγμα PR προς `main`.
- [ ] Έλεγχος ότι η ανάλυση ολοκληρώθηκε επιτυχώς στο tab *Actions* και εμφανίζεται στο SonarCloud.
- [ ] Καταγραφή του αρχικού αριθμού ζητημάτων (Issues) πριν από οποιαδήποτε διόρθωση: `[ΣΥΜΠΛΗΡΩΣΤΕ]`.

## 4. Σύνοψη ζητημάτων

| # | Αρχείο / Μέθοδος | Ζήτημα SonarCloud | CWE | Κατάσταση |
|---|---|---|---|---|
| 1 | `VulnerableController.executeCommand()` | Command Injection via HTTP request parameter | CWE-78 | `[ ]` |
| 2 | `VulnerableController.getFile()` | Path Traversal via HTTP request parameter | CWE-22 | `[ ]` |
| 3 | `VulnerableController.uploadFile()` | Path Traversal via HTTP request parameter | CWE-22 | `[ ]` |
| 4 | `VulnerableController.search()` | Reflected XSS via HTTP request parameter | CWE-79 | `[ ]` |
| 5 | `VulnerableController.deserialize()` | Insecure Deserialization via HTTP request body | CWE-502 | `[ ]` |
| 6 | `VulnerableController.redirect()` | Open Redirect via HTTP request parameter | CWE-601 | `[ ]` |
| 7 | `VulnerableController.hashPassword()` | Weak hash algorithm in a sensitive context | CWE-327 | `[ ]` |
| 8 | `VulnerableApplication.corsConfigurer()` | Enabling CORS is unsafe here | CWE-942 | `[ ]` |
| 9 | `VulnerableController.executeCommand()` | `InterruptedException` is swallowed | CWE-391 | `[ ]` |
| 10 | `application.properties` | Debug feature enabled in production | CWE-489 | `[ ]` |
| 11 | `VulnerableController.login()` | Replace `System.out` with a logger | CWE-532 | `[ ]` |
| 12 | `VulnerableController` (πολλαπλές μέθοδοι) | Replace generic exceptions with specific ones | CWE-397 | `[ ]` |
| 13 | `VulnerableController.getToken()` | Use a `StringBuilder` instead | CWE-400 | `[ ]` |

## 5. Αναλυτική τεκμηρίωση ανά ζήτημα

Για κάθε ζήτημα συμπληρώνονται: (α) το πρόβλημα και (β) οι επιπτώσεις, (γ) ο αρχικός κώδικας, (δ) ο διορθωμένος κώδικας και (ε) η επαλήθευση μέσω νέας ανάλυσης.

---

### Ζήτημα 1 — Command Injection στην `executeCommand()`

- **Τοποθεσία:** `src/main/java/com/example/vulnerable/VulnerableController.java`, μέθοδος `executeCommand()` (γραμμές 108–129).
- **Κανόνας SonarCloud:** *Command Injection via HTTP request parameter*.
- **CWE:** CWE-78 (OS Command Injection).

**Πρόβλημα στον κώδικα**

`[ΣΥΜΠΛΗΡΩΣΤΕ: περιγράψτε ότι η παράμετρος `cmd` καταλήγει αυτούσια στη `Runtime.getRuntime().exec(cmd)`, χωρίς allowlist ή sanitization.]`

**Επιπτώσεις**

`[ΣΥΜΠΛΗΡΩΣΤΕ: εκτέλεση αυθαίρετων εντολών με τα δικαιώματα της εφαρμογής, ανάγνωση/τροποποίηση αρχείων, πλήρης κατάληψη συστήματος (RCE).]`

**Αρχικός κώδικας**

```java
// VULNERABILITY: Command Injection (CWE-78)
@GetMapping("/exec")
public Map<String, Object> executeCommand(@RequestParam String cmd) {
    Map<String, Object> response = new HashMap<>();
    try {
        // Vulnerable: User input directly in shell command
        Process process = Runtime.getRuntime().exec(cmd);
        BufferedReader reader = new BufferedReader(new InputStreamReader(process.getInputStream()));
        StringBuilder output = new StringBuilder();
        String line;
        while ((line = reader.readLine()) != null) {
            output.append(line).append("\n");
        }
        process.waitFor();

        response.put("success", true);
        response.put("output", output.toString());
    } catch (Exception e) {
        response.put("error", e.getMessage());
    }
    return response;
}
```

**Διορθωμένος κώδικας**

`[ΣΥΜΠΛΗΡΩΣΤΕ: π.χ. allowlist επιτρεπόμενων εντολών, αποφυγή shell, χρήση `ProcessBuilder` με ορίσματα και επικύρωση εισόδου.]`

```java
[ΣΥΜΠΛΗΡΩΣΤΕ]
```

**Επαλήθευση**

`[ΣΥΜΠΛΗΡΩΣΤΕ: το ζήτημα δεν εμφανίζεται πλέον στο SonarCloud και η δοκιμή με ύποπτη είσοδο δεν εκτελεί εντολή.]`

---

### Ζήτημα 2 — Path Traversal στην `getFile()`

- **Τοποθεσία:** `VulnerableController.java`, μέθοδος `getFile()` (γραμμές 131–144).
- **Κανόνας SonarCloud:** *Path Traversal via HTTP request parameter*.
- **CWE:** CWE-22 (Improper Limitation of a Pathname to a Restricted Directory).

**Πρόβλημα στον κώδικα**

`[ΣΥΜΠΛΗΡΩΣΤΕ: το `filename` ενώνεται απευθείας με τον κατάλογο `uploads/`, χωρίς canonicalization ή έλεγχο ότι το τελικό path παραμένει εντός του καταλόγου.]`

**Επιπτώσεις**

`[ΣΥΜΠΛΗΡΩΣΤΕ: ανάγνωση αρχείων εκτός του `uploads/` (π.χ. `/etc/passwd`, αρχεία ρυθμίσεων), διαρροή δεδομένων και διαπιστευτηρίων.]`

**Αρχικός κώδικας**

```java
// VULNERABILITY: Path Traversal (CWE-22)
@GetMapping("/files")
public Map<String, Object> getFile(@RequestParam String filename) {
    Map<String, Object> response = new HashMap<>();
    try {
        // Vulnerable: No sanitization of file path
        String filePath = System.getProperty("user.dir") + "/uploads/" + filename;
        String content = new String(Files.readAllBytes(Paths.get(filePath)));
        response.put("content", content);
    } catch (IOException e) {
        response.put("error", "File not found");
    }
    return response;
}
```

**Διορθωμένος κώδικας**

`[ΣΥΜΠΛΗΡΩΣΤΕ: κανονικοποίηση με `Path.toRealPath()`/`normalize()` και έλεγχος `startsWith(baseDir)`.]`

```java
[ΣΥΜΠΛΗΡΩΣΤΕ]
```

**Επαλήθευση**

`[ΣΥΜΠΛΗΡΩΣΤΕ]`

---

### Ζήτημα 3 — Path Traversal στην `uploadFile()`

- **Τοποθεσία:** `VulnerableController.java`, μέθοδος `uploadFile()` (γραμμές 146–163).
- **Κανόνας SonarCloud:** *Path Traversal via HTTP request parameter*.
- **CWE:** CWE-22 (και CWE-434 για μη περιορισμένο upload).

**Πρόβλημα στον κώδικα**

`[ΣΥΜΠΛΗΡΩΣΤΕ: το `filename` από τον χρήστη καθορίζει τη διαδρομή εγγραφής, χωρίς έλεγχο επέκτασης, τύπου ή μεγέθους αρχείου.]`

**Επιπτώσεις**

`[ΣΥΜΠΛΗΡΩΣΤΕ: εγγραφή/αντικατάσταση αρχείων εκτός `uploads/`, ενδεχόμενη επιβίωση web shell, αλλοίωση ρυθμίσεων.]`

**Αρχικός κώδικας**

```java
// VULNERABILITY: Unrestricted File Upload (CWE-434)
@PostMapping("/upload")
public Map<String, Object> uploadFile(@RequestParam("file") String fileContent,
                                      @RequestParam("filename") String filename) {
    Map<String, Object> response = new HashMap<>();
    try {
        // Vulnerable: No file type validation, no size limits
        String uploadPath = System.getProperty("user.dir") + "/uploads/" + filename;
        Files.write(Paths.get(uploadPath), fileContent.getBytes());

        response.put("success", true);
        response.put("filename", filename);
        response.put("path", uploadPath);
    } catch (IOException e) {
        response.put("error", e.getMessage());
    }
    return response;
}
```

**Διορθωμένος κώδικας**

`[ΣΥΜΠΛΗΡΩΣΤΕ: ασφαλές όνομα αρχείου (`Paths.get(filename).getFileName()`), allowlist επεκτάσεων, όριο μεγέθους και έλεγχος προορισμού.]`

```java
[ΣΥΜΠΛΗΡΩΣΤΕ]
```

**Επαλήθευση**

`[ΣΥΜΠΛΗΡΩΣΤΕ]`

---

### Ζήτημα 4 — Reflected XSS στην `search()`

- **Τοποθεσία:** `VulnerableController.java`, μέθοδος `search()` (γραμμές 165–170).
- **Κανόνας SonarCloud:** *Reflected XSS via HTTP request parameter*.
- **CWE:** CWE-79 (Cross-site Scripting).

**Πρόβλημα στον κώδικα**

`[ΣΥΜΠΛΗΡΩΣΤΕ: η παράμετρος `query` επιστρέφεται αυτούσια μέσα σε HTML, χωρίς escaping.]`

**Επιπτώσεις**

`[ΣΥΜΠΛΗΡΩΣΤΕ: εκτέλεση JavaScript στο πρόγραμμα περιήγησης του θύματος, κλοπή cookies/session, phishing, αλλοίωση σελίδας.]`

**Αρχικός κώδικας**

```java
// VULNERABILITY: Cross-Site Scripting (XSS) (CWE-79)
@GetMapping("/search")
public String search(@RequestParam String query) {
    // Vulnerable: Reflects user input without sanitization
    return "<h1>Search Results for: " + query + "</h1>";
}
```

**Διορθωμένος κώδικας**

`[ΣΥΜΠΛΗΡΩΣΤΕ: HTML escaping (π.χ. `HtmlUtils.htmlEscape` ή `StringEscapeUtils.escapeHtml4`) ή επιστροφή JSON και rendering από το frontend.]`

```java
[ΣΥΜΠΛΗΡΩΣΤΕ]
```

**Επαλήθευση**

`[ΣΥΜΠΛΗΡΩΣΤΕ]`

---

### Ζήτημα 5 — Insecure Deserialization στην `deserialize()`

- **Τοποθεσία:** `VulnerableController.java`, μέθοδος `deserialize()` (γραμμές 214–230).
- **Κανόνας SonarCloud:** *Insecure Deserialization via HTTP request body*.
- **CWE:** CWE-502 (Deserialization of Untrusted Data).

**Πρόβλημα στον κώδικα**

`[ΣΥΜΠΛΗΡΩΣΤΕ: το σώμα του HTTP request διαβάζεται απευθείας με `ObjectInputStream.readObject()`, επιτρέποντας gadget chains.]`

**Επιπτώσεις**

`[ΣΥΜΠΛΗΡΩΣΤΕ: απομακρυσμένη εκτέλεση κώδικα (RCE), DoS, παράκαμψη ελέγχων.]`

**Αρχικός κώδικας**

```java
// VULNERABILITY: Insecure Deserialization (CWE-502)
@PostMapping("/deserialize")
public Map<String, Object> deserialize(@RequestBody byte[] data) {
    Map<String, Object> response = new HashMap<>();
    try {
        // Vulnerable: Deserializing untrusted data
        ByteArrayInputStream bis = new ByteArrayInputStream(data);
        ObjectInputStream ois = new ObjectInputStream(bis);
        Object obj = ois.readObject();
        ois.close();

        response.put("result", obj.toString());
    } catch (Exception e) {
        response.put("error", e.getMessage());
    }
    return response;
}
```

**Διορθωμένος κώδικας**

`[ΣΥΜΠΛΗΡΩΣΤΕ: χρήση ασφαλούς μορφής (π.χ. JSON με Jackson), `ObjectInputFilter` αν απαιτείται Java serialization, απόρριψη μη αναμενόμενων τύπων.]`

```java
[ΣΥΜΠΛΗΡΩΣΤΕ]
```

**Επαλήθευση**

`[ΣΥΜΠΛΗΡΩΣΤΕ]`

---

### Ζήτημα 6 — Open Redirect στην `redirect()`

- **Τοποθεσία:** `VulnerableController.java`, μέθοδος `redirect()` (γραμμές 340–345).
- **Κανόνας SonarCloud:** *Open Redirect via HTTP request parameter*.
- **CWE:** CWE-601 (URL Redirection to Untrusted Site).

**Πρόβλημα στον κώδικα**

`[ΣΥΜΠΛΗΡΩΣΤΕ: το `url` χρησιμοποιείται απευθείας στη `sendRedirect()` χωρίς έλεγχο προορισμού.]`

**Επιπτώσεις**

`[ΣΥΜΠΛΗΡΩΣΤΕ: ανακατεύθυνση σε κακόβουλο site, phishing με αξιοπιστία του πανεπιστημιακού domain, κλοπή διαπιστευτηρίων.]`

**Αρχικός κώδικας**

```java
// VULNERABILITY: Open Redirect (CWE-601)
@GetMapping("/redirect")
public void redirect(@RequestParam String url, HttpServletResponse response) throws IOException {
    // Vulnerable: No validation of redirect URL
    response.sendRedirect(url);
}
```

**Διορθωμένος κώδικας**

`[ΣΥΜΠΛΗΡΩΣΤΕ: allowlist σχετικών/εγκεκριμένων προορισμών ή έλεγχος host/ scheme πριν την ανακατεύθυνση.]`

```java
[ΣΥΜΠΛΗΡΩΣΤΕ]
```

**Επαλήθευση**

`[ΣΥΜΠΛΗΡΩΣΤΕ]`

---

### Ζήτημα 7 — Αδύναμος αλγόριθμος hash στην `hashPassword()`

- **Τοποθεσία:** `VulnerableController.java`, μέθοδος `hashPassword()` (γραμμές 361–381).
- **Κανόνας SonarCloud:** *Make sure this weak hash algorithm is not used in a sensitive context here.*
- **CWE:** CWE-327 (Use of a Broken or Risky Cryptographic Algorithm), CWE-916.

**Πρόβλημα στον κώδικα**

`[ΣΥΜΠΛΗΡΩΣΤΕ: χρήση MD5 για κωδικό πρόσβασης, χωρίς salt και με χαμηλό κόστος υπολογισμού.]`

**Επιπτώσεις**

`[ΣΥΜΠΛΗΡΩΣΤΕ: γρήγορη ανάκτηση κωδικών με rainbow tables/brute force, μη ασφαλής αποθήκευση διαπιστευτηρίων.]`

**Αρχικός κώδικας**

```java
// VULNERABILITY: Weak Cryptography (CWE-327)
@PostMapping("/hash")
public Map<String, Object> hashPassword(@RequestBody Map<String, String> request) {
    Map<String, Object> response = new HashMap<>();
    try {
        String password = request.get("password");
        // Vulnerable: Using weak hash algorithm (MD5)
        MessageDigest md = MessageDigest.getInstance("MD5");
        byte[] hash = md.digest(password.getBytes());
        StringBuilder hexString = new StringBuilder();
        for (byte b : hash) {
            hexString.append(String.format("%02x", b));
        }

        response.put("hash", hexString.toString());
        response.put("algorithm", "MD5");
    } catch (Exception e) {
        response.put("error", e.getMessage());
    }
    return response;
}
```

**Διορθωμένος κώδικας**

`[ΣΥΜΠΛΗΡΩΣΤΕ: χρήση BCrypt/Argon2/PBKDF2 με salt και κατάλληλο cost factor (π.χ. `BCryptPasswordEncoder`).]`

```java
[ΣΥΜΠΛΗΡΩΣΤΕ]
```

**Επαλήθευση**

`[ΣΥΜΠΛΗΡΩΣΤΕ]`

---

### Ζήτημα 8 — Μη ασφαλής CORS στο `VulnerableApplication`

- **Τοποθεσία:** `VulnerableApplication.java`, bean `corsConfigurer()` (γραμμές 31–44).
- **Κανόνας SonarCloud:** *Make sure that enabling CORS is safe here.*
- **CWE:** CWE-942 (Permissive Cross-domain Policy with Untrusted Domains).

**Πρόβλημα στον κώδικα**

`[ΣΥΜΠΛΗΡΩΣΤΕ: `allowedOrigins("*")` σε συνδυασμό με `allowCredentials(true)` και wildcard μεθόδους/headers.]`

**Επιπτώσεις**

`[ΣΥΜΠΛΗΡΩΣΤΕ: cross-origin αιτήματα από κακόβουλες σελίδες, διαρροή απαντήσεων/διαπιστευτηρίων, CSRF-like επιθέσεις.]`

**Αρχικός κώδικας**

```java
// VULNERABILITY: Insecure CORS configuration (CWE-942)
@Bean
public WebMvcConfigurer corsConfigurer() {
    return new WebMvcConfigurer() {
        @Override
        public void addCorsMappings(CorsRegistry registry) {
            registry.addMapping("/**")
                    .allowedOrigins("*")  // Allows any origin
                    .allowedMethods("*")  // Allows all HTTP methods
                    .allowedHeaders("*")  // Allows all headers
                    .allowCredentials(true);  // Dangerous with wildcard origin
        }
    };
}
```

**Διορθωμένος κώδικας**

`[ΣΥΜΠΛΗΡΩΣΤΕ: ρητή allowlist origins, μόνο απαραίτητες μέθοδοι/headers, `allowCredentials(false)` όπου είναι εφικτό.]`

```java
[ΣΥΜΠΛΗΡΩΣΤΕ]
```

**Επαλήθευση**

`[ΣΥΜΠΛΗΡΩΣΤΕ]`

---

### Ζήτημα 9 — `InterruptedException` που καταπίνεται στην `executeCommand()`

- **Τοποθεσία:** `VulnerableController.java`, `executeCommand()` (γραμμές 112–127).
- **Κανόνας SonarCloud:** *Either re-interrupt this method or rethrow the `InterruptedException` that can be caught here.*
- **CWE:** CWE-391 (Unchecked Error Condition).

**Πρόβλημα στον κώδικα**

`[ΣΥΜΠΛΗΡΩΣΤΕ: το `process.waitFor()` μπορεί να πετάξει `InterruptedException`, αλλά το γενικό `catch (Exception e)` την καταπίνει χωρίς `Thread.currentThread().interrupt()`.]`

**Επιπτώσεις**

`[ΣΥΜΠΛΗΡΩΣΤΕ: αγνόηση τερματισμού του thread, καθυστερημένο shutdown, απώλεια σήματος διακοπής.]`

**Αρχικός κώδικας**

```java
try {
    // Vulnerable: User input directly in shell command
    Process process = Runtime.getRuntime().exec(cmd);
    BufferedReader reader = new BufferedReader(new InputStreamReader(process.getInputStream()));
    StringBuilder output = new StringBuilder();
    String line;
    while ((line = reader.readLine()) != null) {
        output.append(line).append("\n");
    }
    process.waitFor();

    response.put("success", true);
    response.put("output", output.toString());
} catch (Exception e) {
    response.put("error", e.getMessage());
}
```

**Διορθωμένος κώδικας**

`[ΣΥΜΠΛΗΡΩΣΤΕ: ξεχωριστό `catch (InterruptedException e)` με `Thread.currentThread().interrupt()` και επαναφορά σφάλματος.]`

```java
[ΣΥΜΠΛΗΡΩΣΤΕ]
```

**Επαλήθευση**

`[ΣΥΜΠΛΗΡΩΣΤΕ]`

---

### Ζήτημα 10 — Ενεργοποιημένο debug στην `application.properties`

- **Τοποθεσία:** `src/main/resources/application.properties` (γραμμές 7–10).
- **Κανόνας SonarCloud:** *Make sure this debug feature is deactivated before delivering the code in production.*
- **CWE:** CWE-489 (Active Debug Code).

**Πρόβλημα στον κώδικα**

`[ΣΥΜΠΛΗΡΩΣΤΕ: `debug=true` και εκτενές DEBUG logging ενεργό στην παραγωγή.]`

**Επιπτώσεις**

`[ΣΥΜΠΛΗΡΩΣΤΕ: αποκάλυψη εσωτερικών πληροφοριών, αυξημένος όγκος logs με ευαίσθητα δεδομένα, πληροφορίες για επίθεση.]`

**Αρχικός κώδικας**

```properties
# VULNERABILITY: Debug mode enabled (CWE-489)
debug=true
logging.level.root=DEBUG
logging.level.org.springframework.web=DEBUG
```

**Διορθωμένος κώδικας**

`[ΣΥΜΠΛΗΡΩΣΤΕ: απενεργοποίηση debug και χρήση προφίλ (`application-prod.properties`) με επίπεδο INFO/WARN.]`

```properties
[ΣΥΜΠΛΗΡΩΣΤΕ]
```

**Επαλήθευση**

`[ΣΥΜΠΛΗΡΩΣΤΕ]`

---

### Ζήτημα 11 — `System.out` αντί για logger στην `login()`

- **Τοποθεσία:** `VulnerableController.java`, μέθοδος `login()` (γραμμή 89).
- **Κανόνας SonarCloud:** *Replace this use of `System.out` by a logger.*
- **CWE:** CWE-532 (Insertion of Sensitive Information into Log File).

**Πρόβλημα στον κώδικα**

`[ΣΥΜΠΛΗΡΩΣΤΕ: εκτύπωση του SQL query (με διαπιστευτήρια) στο stdout αντί για δομημένο logger.]`

**Επιπτώσεις**

`[ΣΥΜΠΛΗΡΩΣΤΕ: διαρροή κωδικών στα logs, μη διαχειρίσιμη έξοδος, αδυναμία ελέγχου επιπέδου logging.]`

**Αρχικός κώδικας**

```java
// Vulnerable: Direct string concatenation simulating SQL injection
String query = "SELECT * FROM users WHERE username = '" + username + "' AND password = '" + password + "'";
System.out.println("Query: " + query);  // This would be vulnerable in real SQL
```

**Διορθωμένος κώδικας**

`[ΣΥΜΠΛΗΡΩΣΤΕ: ιδιωτικό `static final Logger` (SLF4J) και καταγραφή χωρίς ευαίσθητα δεδομένα.]`

```java
[ΣΥΜΠΛΗΡΩΣΤΕ]
```

**Επαλήθευση**

`[ΣΥΜΠΛΗΡΩΣΤΕ]`

---

### Ζήτημα 12 — Γενικές εξαιρέσεις (`catch (Exception e)`)

- **Τοποθεσία:** `VulnerableController.java`, πολλαπλές μέθοδοι.
- **Κανόνας SonarCloud:** *Replace generic exceptions with specific library exceptions or a custom exception.*
- **CWE:** CWE-397 (Declaration of Throws for Generic Exception).

**Πρόβλημα στον κώδικα**

`[ΣΥΜΠΛΗΡΩΣΤΕ: όλες οι μέθοδοι χρησιμοποιούν `catch (Exception e)`, κρύβοντας διαφορετικές αιτίες αποτυχίας και επιτρέποντας ακούσια κατάπνιξη σφαλμάτων.]`

**Ενδεικτικές θέσεις**

| Μέθοδος | Γραμμή |
|---|---|
| `executeCommand()` | 125 |
| `proxy()` | 192 |
| `evaluate()` | 208 |
| `deserialize()` | 226 |
| `parseXml()` | 271 |
| `parseYaml()` | 288 |
| `errorTest()` | 353 |
| `hashPassword()` | 377 |

**Επιπτώσεις**

`[ΣΥΜΠΛΗΡΩΣΤΕ: απόκρυψη πραγματικών σφαλμάτων, λανθασμένη διαχείριση, δυσκολία debugging, πιθανή παράκαμψη ελέγχων.]`

**Αρχικός κώδικας**

```java
} catch (Exception e) {
    response.put("error", e.getMessage());
}
```

**Διορθωμένος κώδικας**

`[ΣΥΜΠΛΗΡΩΣΤΕ: στοχευμένα catches (`IOException`, `InterruptedException`, `IllegalArgumentException`, `SecurityException` κ.λπ.) και κοινή διαχείριση μέσω `@ControllerAdvice`/custom exception.]`

```java
[ΣΥΜΠΛΗΡΩΣΤΕ]
```

**Επαλήθευση**

`[ΣΥΜΠΛΗΡΩΣΤΕ]`

---

### Ζήτημα 13 — Χρήση `StringBuilder` στην `getToken()`

- **Τοποθεσία:** `VulnerableController.java`, μέθοδος `getToken()` (γραμμές 325–338).
- **Κανόνας SonarCloud:** *Use a `StringBuilder` instead.*
- **CWE:** CWE-400 (Uncontrolled Resource Consumption) — ζήτημα απόδοσης.

**Πρόβλημα στον κώδικα**

`[ΣΥΜΠΛΗΡΩΣΤΕ: η συσσώρευση `token += ...` μέσα σε βρόχο δημιουργεί νέα αντικείμενα String σε κάθε επανάληψη.]`

**Επιπτώσεις**

`[ΣΥΜΠΛΗΡΩΣΤΕ: περιττή κατανάλωση μνήμης/CPU, υποβάθμιση απόδοσης σε μεγαλύτερα μηνύματα.]`

**Αρχικός κώδικας**

```java
// VULNERABILITY: Insecure Randomness (CWE-330)
@GetMapping("/token")
public Map<String, Object> getToken() {
    // Vulnerable: Random is not cryptographically secure
    Random random = new Random();
    String token = "";
    for (int i = 0; i < 16; i++) {
        token += (char) ('a' + random.nextInt(26));
    }

    Map<String, Object> response = new HashMap<>();
    response.put("token", token);
    return response;
}
```

**Διορθωμένος κώδικας**

`[ΣΥΜΠΛΗΡΩΣΤΕ: `StringBuilder` για τη συσσώρευση και, εφόσον πρόκειται για token ασφαλείας, `SecureRandom`.]`

```java
[ΣΥΜΠΛΗΡΩΣΤΕ]
```

**Επαλήθευση**

`[ΣΥΜΠΛΗΡΩΣΤΕ]`

---

## 6. Αποτελέσματα επανεξέτασης

| Μετρική | Πριν | Μετά |
|---|---|---|
| Vulnerabilities | `[ΣΥΜΠΛΗΡΩΣΤΕ]` | `[ΣΥΜΠΛΗΡΩΣΤΕ]` |
| Security Hotspots | `[ΣΥΜΠΛΗΡΩΣΤΕ]` | `[ΣΥΜΠΛΗΡΩΣΤΕ]` |
| Code Smells | `[ΣΥΜΠΛΗΡΩΣΤΕ]` | `[ΣΥΜΠΛΗΡΩΣΤΕ]` |
| Coverage | `[ΣΥΜΠΛΗΡΩΣΤΕ]` | `[ΣΥΜΠΛΗΡΩΣΤΕ]` |

## 7. Παραδοτέο zip

Προτεινόμενη δομή:

```text
am-2026-2027/
├── τεκμηρίωση.pdf              # εξαγωγή του παρόντος εγγράφου σε PDF
├── πηγαίος-κώδικας/            # το τροποποιημένο src/ και pom.xml
└── sonar/                      # προαιρετικά screenshots πριν/μετά
```

## Αναφορές

- OWASP Top 10 (2021): https://owasp.org/Top10/
- CWE: https://cwe.mitre.org/
- SonarCloud documentation: https://docs.sonarcloud.io/
- SonarSource rules: https://rules.sonarsource.com/java/
