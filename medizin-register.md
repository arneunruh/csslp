### **1. Use Case: Patienteneinwilligung (Consent Management)**
#### **Ablauf:**
1. **Patient registriert sich** im System (z.B. über Portal oder Arztpraxis).
2. **Einwilligungsformular** wird angezeigt:
   - Opt-in für Diagnose-/Therapiedaten.
   - Optionale Freigabe für Forschung (mit Pseudonymisierung).
3. **Digitale Signatur**:
   - Patient bestätigt per OTP/SMS oder biometrischer Authentifizierung.
4. **Speicherung**:
   - Einwilligung wird **verschlüsselt** im Register abgelegt.
   - *Sicherheit*: Hash-Wert der Einwilligung für Non-Repudiation.

---

### **2. Use Case: Datenerfassung & -änderung durch Arzt/Erfasser**
#### **Ablauf:**
1. **Arzt loggt sich ein** (2FA-Pflicht).
2. **Patient auswählen**:
   - System zeigt nur Patienten mit gültiger Einwilligung an.
3. **Daten erfassen/bearbeiten**:
   - Diagnose (ICD-10), Medikamente, Behandlungsplan.
4. **Speicherung**:
   - Daten werden **feldweise verschlüsselt** (z.B. Medikamentendosis).
   - *Sicherheit*:
     - Nur der erfassende Arzt sieht Klartextdaten.
     - Änderungen werden **protokolliert** (Wer? Wann? Was?).

---

### **3. Use Case: Pseudonymisierung durch Vertrauensstelle**
#### **Ablauf:**
1. **Trigger**:
   - Neue Patientendaten werden erfasst oder für Forschung freigegeben.
2. **Pseudonymisierungsprozess**:
   - Name → Hash-Wert (z.B. SHA-256 mit Salt).
   - Geburtsdatum → Altersgruppe (z.B. "40–50").
3. **Speicherung**:
   - Pseudonymisierte Daten werden in einem **separaten Speicher** abgelegt.
   - *Sicherheit*: Vertrauensstelle hat **keinen Zugriff auf Klartextdaten**.

---

### **4. Use Case: Forschungszugriff (Anonymisierte Daten)**
#### **Ablauf:**
1. **Forscher beantragt Zugriff**:
   - Antrag wird von der Vertrauensstelle geprüft.
2. **Freigabe**:
   - Forscher erhält nur pseudonymisierte Datensätze (z.B. für Studien).
3. **Nutzung**:
   - Forschungsergebnisse werden **ohne Rückverfolgbarkeit** veröffentlicht.

---

### **5. Use Case: Notfallzugriff (De-Pseudonymisierung)**
#### **Ablauf:**
1. **Medizinische Dringlichkeit**:
   - Arzt beantragt Zugriff auf Klartextdaten (z.B. für lebensrettende Behandlung).
2. **Genehmigung**:
   - Vertrauensstelle prüft und gibt temporären Zugriff frei.
3. **Protokollierung**:
   - Alle Schritte werden **unveränderlich** logged.

---

### **6. Use Case: Datenlöschung (DSGVO-Recht auf Löschung)**
#### **Ablauf:**
1. **Patient fordert Löschung** an.
2. **System prüft**:
   - Gibt es laufende Studien mit den Daten?
3. **Löschprozess**:
   - Klartextdaten werden unwiderruflich gelöscht.
   - Pseudonymisierte Daten bleiben (falls für Forschung freigegeben).

---

### **7. Stakeholder inklusive Misuse**
1. Patient
2. Arzt
3. Forschung
4. Vertrauensstelle
5. Administratoren und Entwickler
6. Staat (DSGVO)
7. Arzneimittelhersteller
8. Hosting
9. Andere Unternehmen
10. Andere Staaten
11. Aktivisten
12. Organisierte Kriminalität

#### **Mögliche Missbräuche:**
- **Patient**: Daten manipulieren (z.B. für Versicherungsbetrug).
- **Arzt**: Therapieerfolge fälschen.
- **Forschung**: Ergebnisse schönen oder Konkurrenz schädigen.
- **Vertrauensstelle**: Pseudonymisierung umgehen.
- **Entwickler**: Backdoors einbauen.
- **Administrator**: Daten leaken.
- **Arzneimittelhersteller**: Daten manipulieren für Marktvorteile.
- **Cloud Provider**: Informationen unrechtmäßig weitergeben.
- **Aktivisten**: Forschung sabotieren.
- **Staaten**: Plattform ausspionieren.
- **Organisierte Kriminalität**: Daten für Schwarzmarkt nutzen.

---

### **Berechtigungsmatrix**
*(X = Berechtigung vorhanden | – = Keine Berechtigung)*

Zugriff nur auf die jeweilige Ressource (Arztpraxis, Patienten, Forschungspartner, ...)

| **Rolle**               | **Patient** | **Arzt** | **Forscher** | **Vertrauensstelle** | **Admin** |
|-------------------------|------------|----------|--------------|-----------------------|-----------|
| **1. Einwilligungsmanagement** |             |          |              |                       |           |
| - Einwilligung abgeben | ✔️         | –        | –            | –                     | –         |
| - Einwilligung widerrufen | ✔️       | –        | –            | –                     | –         |
| **2. Datenerfassung**   |             |          |              |                       |           |
| - Patienten auswählen (nur mit Einwilligung) | –      | ✔️      | –            | –                     | –         |
| - Diagnosedaten erfassen | –          | ✔️      | –            | –                     | –         |
| - Medikamente bearbeiten | –          | ✔️      | –            | –                     | –         |
| **3. Pseudonymisierung** |             |          |              |                       |           |
| - Daten pseudonymisieren | –          | –        | –            | ✔️                   | –         |
| - Pseudonymisierungsschlüssel verwalten | –      | –        | –            | ✔️                   | –         |
| **4. Forschungszugriff** |             |          |              |                       |           |
| - Anonymisierte Daten abrufen | –          | –        | ✔️          | –                     | –         |
| - Zugriff auf Klartextdaten beantragen (Notfall) | –      | ✔️      | –            | ✔️                   | –         |
| **5. Notfallzugriff**   |             |          |              |                       |           |
| - Temporären Klartextzugriff genehmigen | –        | –        | –            | ✔️                   | –         |
| **6. Datenlöschung**    |             |          |              |                       |           |
| - Löschanfrage einreichen | ✔️         | –        | –            | –                     | –         |
| - Löschung durchführen (nach Prüfung) | –      | –        | –            | ✔️                   | ✔️       |
| **7. Systemverwaltung**  |             |          |              |                       |           |
| - Benutzer verwalten (Rollen zuweisen) | –        | –        | –            | –                     | ✔️       |
| - Audit Logs einsehen | –          | –        | –            | ✔️                   | ✔️       |
| - Systemkonfiguration ändern | –      | –        | –            | –                     | ✔️       |




### **Funktionale Anforderungen**

1. Usermanagement
   1. Rollen- und Rechte
2. Authtifizierung 
3. Autorisierung
   1. Berechtigungsprüfung
4. Verschlüsselung 
5. Datenintegrität
6. Pseudonymisierung

Als Admin möchte ich User anlegen können und ihnen Rollen zuteilen, um berechtigten Zugriff auf die Anwendung und erforderlichen Daten zu gewährleisten.

Akzeptanzkriterien:

- Ich kann Rollen anlegen.
  - ID, Name
- Ich kann User anlegen.
  - ID, Namen, Rolle
  - Kontaktinformation
- Ich kann User editieren.
- Ich kann User löschen.

Als User [Patient, Arzt, Forschung, Vertrauenstelle] möchte ich mich an der Anwendung authentifzieren, um die jeweiligen Use Cases meiner Rolle ausführen zu können. 

Akzeptanzkritierien:

- Als Patient kann sich nur mit seiner Gesundheitskarte und E-Mail.
- Als Arzt kann ich mich mit meiner ArztId anmelden.
- ...

Als System prüfe ich die jeweilge Anmeldung gegen das bestehende Usermanagement, um nur berechtigten Usern Zugriff zu gewähren. 

Akzeptanzkriterien:

- ...

Als System prüfe ich für jeden Datenzugriff, ob der angemeldete User in der Berechtigungsmatrix einen entsprechende Rolle besitzt, um die Datenvertraulichkeit und -integrität sicherzustellen. 

Akzeptanzkriterien:

- GIVEN: Ein Nutzer ist angemeldet
- WHEN: Der Nutzer greift auf den Endpunkt zur Datenerfassung zu.
- THEN: Nutzer besitzt die Rolle Arzt. 

- GIVEN: Ein Nutzer ist angemeldet
- WHEN: Der Nutzer greift auf den Endpunkt zur Datenänderung zu.
- THEN: Nutzer besitzt die Rolle Arzt. 

- GIVEN: Ein Nutzer ist angemeldet
- WHEN: Der Nutzer greift auf den Endpunkt zur Datenauswertung zu.
- THEN: Nutzer besitzt die Rolle Forschung. 

### **Nichtfunktionale Anforderungen**

- **Administrator**: Daten leaken.

Als System verhindere ich, dass ein Administrator Daten in nutzbarer Form exportieren kann. 

Akzeptanzkriterien:

- Ein Administrator kann in einem Zeitraum von zwei Stunden unter Nutzung von 10 verschiedenen Methoden Daten nicht erfolgreich exportieren. 

- **Aktivisten**: Forschung sabotieren.
  - DoS

Als System verhindere ich, dass Angreifer öffentliche Schnittstellen blockieren. 

- Ich greife in 30 Sekunden 100.000x auf unsere Schnittstellen zu und die Schnittstellen bleiben erreichbar. 

---

### **Zusammenfassung der Sicherheitsmechanismen**
| Use Case               | CSSLP-Kontrollen                                                                 |
|------------------------|----------------------------------------------------------------------------------|
| Einwilligung           | Digitale Signatur, Audit Logs                                                    |
| Datenerfassung         | RBAC, Feldverschlüsselung                                                        |
| Pseudonymisierung      | Separation of Duties, Hashing mit Salt                                           |
| Forschungszugriff      | Anonymisierung, Zugriffsbeschränkung                                             |
| Notfallzugriff         | 4-Augen-Prinzip, Protokollierung                                                 |
| Datenlöschung          | Automatisierte Löschroutinen, Compliance-Nachweis                                |

