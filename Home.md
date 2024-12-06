# GreekPseudoCode Extension

Το **GreekPseudoCode** είναι ένα Visual Studio Code extension που έχει σχεδιαστεί για να υποστηρίζει την επεξεργασία κώδικα ψευδογλώσσας, όπως αυτή χρησιμοποιείται από το Ελληνικό Ανοικτό Πανεπιστήμιο (ΕΑΠ). Το extension προσφέρει χρωματισμό συντακτικών λέξεων-κλειδιών, καθώς και αυτόματη διαμόρφωση (indentation) για τη διευκόλυνση των χρηστών.

---

# Manual Page

Μπορείτε να επισκεφθείτε το Manual Page για περισσότερες πληροφορίες σχετικά με τις λειτουργίες και συντακτικές δυνατότητες του εργαλείου εδώ:  
[Manual Page](https://greek-pseudocode-manual.readthedocs.io/operators.html)

Μπορείτε να δείτε το επίσημο Manual Page repository εδώ:  
[Manual Page Repository GitHub](https://github.com/AchilleasMakris/readthedocs)

---



## Χαρακτηριστικά

- **Συντακτικός Χρωματισμός**: Υποστηρίζει λέξεις-κλειδιά όπως:
### `ΑΛΓΟΡΙΘΜΟΣ`, `ΑΡΧΗ`, `ΔΕΔΟΜΕΝΑ`, `ΕΑΝ`, `ΓΙΑ`, `ΕΝΟΣΩ`, `ΑΛΛΙΩΣ`, `ΜΕΧΡΙ`, `ΜΕ ΒΗΜΑ`, `ΕΠΑΝΑΛΑΒΕ`, `ΤΟΤΕ`, `ΣΤΑΘΕΡΕΣ`, `ΕΙΣΟΔΟΣ`, `ΕΞΟΔΟΣ`, `ΕΑΝ-ΤΕΛΟΣ`, `ΕΝΟΣΩ-ΤΕΛΟΣ`, `ΤΕΛΟΣ-ΔΙΑΔΙΚΑΣΙΑΣ`, `ΓΙΑ-ΤΕΛΟΣ`, `ΤΕΛΟΣ`, `INTEGER`, `REAL`, `CHAR`, `ARRAY`, `BOOLEAN`

- **Αυτόματη Εσοχή (Indentation)**: Η δομή του κώδικα ευθυγραμμίζεται αυτόματα, με βάση τη λογική των nested loops και συνθηκών.
- **Υποστήριξη της Ελληνικής Ψευδογλώσσας**: Ειδικά σχεδιασμένο για την ψευδογλώσσα που διδάσκεται στο ΕΑΠ.
---

## Εγκατάσταση

### Απαιτήσεις
- Εγκατεστημένο το Visual Studio Code απο το Version 1.6 και μετά.
- Υπολογιστής με λειτουργικό σύστημα **Windows**, **Linux** ή **MacOS**.
- <u> Ο **Compiler** δουλεύει μόνο σε **Windows**.</u>

### Βήματα Εγκατάστασης
1. Κατεβάστε και εγκαταστήστε το extension από το [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=GreekPseudoCode.greekpseudocode).
2. Εναλλακτικά, κατεβάστε το `.vsix` αρχείο από το repository και εγκαταστήστε το χειροκίνητα με αυτόν τον οδηγό [Manual vsix Installation](https://code.visualstudio.com/docs/editor/extension-marketplace#_install-from-a-vsix).

### **<u>Προαπαιτούμενα Προγράμματα Για τον Compiler</u>**

Για να λειτουργήσει σωστά το extension με τον Compiler, πρέπει να έχετε εγκαταστήσει τα παρακάτω προγράμματα:

- **GCC (GNU Compiler Collection)**  
  Κατεβάστε και εγκαταστήστε το GCC (έκδοση 10.3.0) από το παρακάτω άρθρο:  
  - [Οδηγίες Εγκατάστασης GCC 10.3.0](https://jmeubank.github.io/tdm-gcc/articles/2021-05/10.3.0-release)

- **Compiler του ΕΑΠ**  
  Κατεβάστε τον compiler του ΕΑΠ από το παρακάτω σύνδεσμο:  
  - [ΕΑΠ Compiler Install](https://www.dropbox.com/scl/fi/oyeb7jz435l0joglm2h6f/EAP_COMPILER_INSTALL.zip?rlkey=6fzwyljofa1aurpxmj4bvyvo2&st=4ix0b9i7&dl=0)

- **Tutorial Εγκατάστασης**  
  Για βοήθεια με την εγκατάσταση, μπορείτε να παρακολουθήσετε το παρακάτω tutorial στο YouTube:  
  - [Οδηγίες Εγκατάστασης GCC και ΕΑΠ Compiler](https://www.youtube.com/watch?v=EghV1phuO7s)

---

## Χρήση

1. Ανοίξτε ένα αρχείο ψευδογλώσσας (με κατάληξη `.eap`).
2. Ξεκινήστε να γράφετε κώδικα χρησιμοποιώντας λέξεις-κλειδιά όπως `ΑΛΓΟΡΙΘΜΟΣ`, `ΑΡΧΗ`, `ΔΕΔΟΜΕΝΑ`, `ΕΑΝ`, `ΓΙΑ`, `ΕΝΟΣΩ`, `ΑΛΛΙΩΣ`, `ΜΕΧΡΙ`, `ΜΕ ΒΗΜΑ`, `ΕΠΑΝΑΛΑΒΕ`, `ΤΟΤΕ`, `ΣΤΑΘΕΡΕΣ`, `ΕΙΣΟΔΟΣ`, `ΕΞΟΔΟΣ`, `ΕΑΝ-ΤΕΛΟΣ`, `ΕΝΟΣΩ-ΤΕΛΟΣ`, `ΤΕΛΟΣ-ΔΙΑΔΙΚΑΣΙΑΣ`, `ΓΙΑ-ΤΕΛΟΣ`, `ΤΕΛΟΣ`, `INTEGER`, `REAL`, `CHAR`, `ARRAY`, `BOOLEAN` κλπ.
3. Δείτε τον συντακτικό χρωματισμό και απολαύστε τη βελτιωμένη εμπειρία κωδικοποίησης με αυτόματη εσοχή!

---

## Παραδείγματα

### Παράδειγμα Συνθήκης
![](https://i.imgur.com/v33yVRq.gif)

### Παράδειγμα Compile & Run
![](https://i.imgur.com/FdbcR69.gif)
