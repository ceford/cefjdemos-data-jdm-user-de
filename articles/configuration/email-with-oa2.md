<!--
{
    "source": "https://guide.joomla.org/user-guide/configuration/sending-email-using-oauth-2-0",
    "title": "E-Mail mit OAuth 2.0 senden",
    "description": " ",
    "author": ""
}
-->

Seit Version 6.2 unterstützt Joomla die OAuth-2.0-Authentifizierung für SMTP-Verbindungen.

Anstatt das Passwort des SMTP-Kontos zu speichern, autorisiert Joomla den Zugriff über den Mailanbieter. Der Anbieter gibt ein langlebiges **Refresh-Token** zurück, das Joomla später verwenden kann, um kurzlebige **Access-Tokens** für die SMTP-Authentifizierung anzufordern.

Der grundlegende Ablauf ist:

    Joomla
      ↓
    Autorisierungsseite des OAuth-Anbieters
      ↓
    Benutzer meldet sich an und gewährt Zugriff
      ↓
    Anbieter leitet zurück zu Joomla
      ↓
    Joomla empfängt einen Autorisierungscode
      ↓
    Joomla tauscht den Code gegen Tokens ein
      ↓
    Refresh-Token wird gespeichert
      ↓
    Access-Tokens werden erstellt, wenn eine SMTP-Authentifizierung erforderlich ist

Das SMTP-Passwort wird daher nicht für die OAuth-2.0-Authentifizierung verwendet.

## Bevor Sie beginnen

Die Einrichtung besteht aus mehreren Schritten.

1.  Erstellen oder registrieren Sie eine OAuth-Anwendung bei Ihrem Mailanbieter.
2.  Konfigurieren Sie die zulässige Umleitungs-URI der Anwendung.
3.  Konfigurieren Sie die erforderlichen SMTP-Berechtigungen oder OAuth-Scopes.
4.  Erstellen Sie eine Client-ID und ein Client-Secret.
5.  Falls vom Anbieter erforderlich, veröffentlichen, implementieren oder aktivieren Sie die OAuth-Anwendung.
6.  Warten Sie, bis Änderungen auf Seiten des Anbieters übernommen wurden. Abhängig vom Anbieter und der Mandantenkonfiguration kann dies ungefähr bis zu einer Stunde dauern.
7.  Geben Sie die OAuth-Einstellungen in Joomla ein.
8.  Speichern Sie die Joomla-Konfiguration.
9.  Starten Sie die OAuth-Autorisierung in Joomla.
10.  Melden Sie sich beim SMTP-Konto an und gewähren Sie die angeforderte Berechtigung.
11.  Überprüfen Sie, ob Joomla ein Refresh-Token empfangen und gespeichert hat.
12.  Senden Sie eine Test-E-Mail.

Gehen Sie nicht davon aus, dass eine neu erstellte oder geänderte OAuth-Anwendung sofort verwendet werden kann. Änderungen an der Konfiguration auf Seiten des Anbieters können einige Zeit benötigen, bis sie wirksam werden.

## Joomla-OAuth-2.0-Einstellungen

Öffnen Sie:

    System
    → Globale Konfiguration
    → Server
    → E-Mail

Wählen Sie:

    Mailer: SMTP
    SMTP-Authentifizierung: OAuth 2.0

Joomla zeigt anschließend die Konfigurationsfelder für OAuth 2.0 an.

### Absender-E-Mail-Adresse

Die konfigurierte **Absender-E-Mail-Adresse** sollte mit dem für den SMTP-Benutzernamen verwendeten Postfach übereinstimmen.

Beispiel:

    Absender-E-Mail-Adresse:
    user@example.com
    
    SMTP-Benutzername:
    user@example.com

Bei der standardmäßigen OAuth-2.0-SMTP-Einrichtung sollten sich beide Werte auf dasselbe Postfach beziehen.

Die Verwendung einer anderen Absenderadresse kann zusätzliche Berechtigungen auf Seiten des Anbieters erfordern, etwa **Senden als**, Aliase oder delegierte Postfachberechtigungen. Andernfalls kann der Anbieter die Nachricht ablehnen.

### SMTP-Benutzername

Der SMTP-Benutzername identifiziert das Postfach, das Joomla für die SMTP-Authentifizierung verwendet.

Normalerweise handelt es sich dabei um die vollständige E-Mail-Adresse:

    user@example.com

Das während des OAuth-Ablaufs autorisierte Konto sollte normalerweise dasselbe Konto sein.

### OAuth2-Client-ID

Die Client-ID identifiziert die beim Mailanbieter registrierte OAuth-Anwendung.

Sie wird vom Anbieter generiert, wenn die OAuth-Anwendung oder der OAuth-Client erstellt wird.

Beispiel:

    aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee

Die Client-ID ist kein Geheimnis.

### OAuth2-Client-Secret

Das Client-Secret authentifiziert die Joomla-OAuth-Anwendung beim Anbieter.

Es wird vom Anbieter zusammen mit der OAuth-Anwendung oder nach deren Erstellung angelegt.

Beispiel:

    OAuth2-Client-Secret:
    ••••••••••••••••

Das Client-Secret muss vertraulich behandelt werden.

Es sollte nicht:

*   veröffentlicht werden
*   in ein öffentliches Repository übertragen werden
*   in die Dokumentation aufgenommen werden
*   zwischen voneinander unabhängigen Joomla-Installationen geteilt werden, es sei denn, es wird absichtlich dieselbe OAuth-Anwendung verwendet

### OAuth2-Scope

Der Scope teilt dem Anbieter mit, welche Berechtigungen Joomla anfordert.

Scopes sind anbieterspezifisch.

Für die SMTP-Authentifizierung gewährt der Scope normalerweise die Berechtigung, auf das Postfach des Benutzers zuzugreifen oder darüber E-Mails zu senden.

Es können ein oder mehrere Scopes angefordert werden.

Wenn mehrere Scopes erforderlich sind, werden sie normalerweise durch Leerzeichen getrennt:

    scope1 scope2 scope3

Der genaue Scope-Wert hängt vom Mailanbieter ab.

### OAuth2-Autorisierungs-URL

Die Autorisierungs-URL ist der Endpunkt des Anbieters, an dem sich der Benutzer anmeldet und Joomla Zugriff gewährt.

Joomla leitet den Administrator zu dieser URL weiter, wenn die OAuth-Autorisierung gestartet wird.

Der Anbieter:

1.  authentifiziert den Benutzer
2.  zeigt die angeforderten Berechtigungen an
3.  bittet, falls erforderlich, um Zustimmung
4.  leitet den Browser zurück zu Joomla

Die genaue URL hängt vom Anbieter ab.

### OAuth2-Token-URL

Die Token-URL ist der Endpunkt des Anbieters, den Joomla zum Austausch von OAuth-Anmeldedaten verwendet.

Sie wird für zwei wichtige Vorgänge verwendet.

Erstens nach der Autorisierung:

    Autorisierungscode
        ↓
    Token-Endpunkt
        ↓
    Access-Token + Refresh-Token

Später:

    Refresh-Token
        ↓
    Token-Endpunkt
        ↓
    neues Access-Token

Der Administrator interagiert normalerweise nie direkt mit diesem Endpunkt.

## OAuth-Weiterleitungs-URI

OAuth-Anbieter verlangen, dass die Callback-URL von Joomla bei der OAuth-Anwendung registriert wird.

Für Joomla lautet die Callback-URL:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Ersetzen Sie:

    https://www.example.com

durch die tatsächliche URL der Joomla-Website.

Die beim Anbieter konfigurierte Weiterleitungs-URI muss mit der URI übereinstimmen, die Joomla während der Autorisierung sendet.

Prüfen Sie insbesondere:

*   Protokoll
*   Hostname
*   Pfad
*   Abfragezeichenfolge
*   Joomla-Administrationspfad

Beispielsweise sind:

    https://example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

und:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

unterschiedliche Weiterleitungs-URIs.

## Zusammenfassung für Microsoft 365

Für eine typische Microsoft-365-Konfiguration mit nur einem Mandanten verwenden Sie:

    SMTP-Host:
    smtp.office365.com
    
    SMTP-Port:
    587
    
    SMTP-Sicherheit:
    STARTTLS
    
    SMTP-Authentifizierung:
    OAuth 2.0
    
    Absender-E-Mail-Adresse:
    user@example.com
    
    SMTP-Benutzername:
    user@example.com
    
    OAuth2-Client-ID:
    <Application (client) ID>
    
    OAuth2-Clientgeheimnis:
    <Client Secret Value>
    
    OAuth2-Bereich:
    https://outlook.office.com/SMTP.Send offline_access
    
    OAuth2-Autorisierungs-URL:
    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize
    
    OAuth2-Token-URL:
    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token

Registrieren Sie diese Weiterleitungs-URI in Microsoft Entra:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Stellen Sie außerdem sicher, dass **Authenticated SMTP** für das Postfach aktiviert ist.

Warten Sie nach Änderungen an der Anwendung, den Berechtigungen oder den Exchange-Einstellungen bis zu etwa einer Stunde, damit die Änderungen übernommen werden.

### Übersicht über Microsoft 365

Die Microsoft-Konfiguration besteht aus:

1.  Registrieren einer Anwendung in Microsoft Entra.
2.  Konfigurieren der Joomla-Weiterleitungs-URI.
3.  Konfigurieren delegierter SMTP-Berechtigungen.
4.  Erstellen eines Clientgeheimnisses.
5.  Sicherstellen, dass SMTP AUTH für das Postfach aktiviert ist.
6.  Falls erforderlich, Warten auf die Übernahme von Konfigurationsänderungen.
7.  Eingeben der Anwendungseinstellungen in Joomla.
8.  Autorisieren des Postfachs über Joomla.

Änderungen an Anwendungsregistrierungen, Berechtigungen, Einwilligungen oder Exchange-Einstellungen werden möglicherweise nicht sofort wirksam. In einigen Umgebungen kann die Übernahme bis zu etwa einer Stunde dauern.

### 1. Registrieren der Anwendung

Öffnen Sie das Microsoft-Entra Admin Center.

Navigieren Sie zu:

    Identity
    → Applications
    → App registrations
    → New registration

Geben Sie beispielsweise folgenden Namen ein:

    Joomla SMTP OAuth

Für eine Joomla-Installation, die mit einer Microsoft-365-Organisation verwendet wird, ist normalerweise eine Registrierung für nur einen Mandanten geeignet:

    Accounts in this organizational directory only

Notieren Sie nach der Registrierung:

    Application (client) ID
    Directory (tenant) ID

Beide Werte sind auf der Übersichtsseite der Anwendung verfügbar.

### 2. Konfigurieren der Weiterleitungs-URI

Öffnen Sie:

    App registrations
    → Joomla SMTP OAuth
    → Authentication

Fügen Sie eine Plattform hinzu:

    Web

Registrieren Sie die Joomla-Callback-URL:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Verwenden Sie die tatsächliche URL der Joomla-Website.

### 3. Konfigurieren der SMTP-Berechtigungen

Joomla benötigt delegierten SMTP-Zugriff.

Die SMTP-Berechtigung lautet:

    https://outlook.office.com/SMTP.Send

Joomla benötigt außerdem ein Aktualisierungstoken, damit die SMTP-Authentifizierung weiterhin funktioniert, ohne dass sich der Administrator erneut anmelden muss.

Daher sollte der Joomla-Bereich Folgendes enthalten:

    offline_access

Der endgültige Bereich lautet:

    https://outlook.office.com/SMTP.Send offline_access

Abhängig von den Microsoft-Entra-Richtlinien der Organisation kann die Zustimmung eines Administrators erforderlich sein.

### 4. Erstellen des Clientgeheimnisses

Navigieren Sie zu:

    App registrations
    → Joomla SMTP OAuth
    → Certificates & secrets
    → Client secrets
    → New client secret

Erstellen Sie ein Geheimnis.

Microsoft zeigt Werte an wie:

    Secret ID
    Value

Joomla benötigt den tatsächlichen:

    Value

Geben Sie nicht die Secret ID ein.

Speichern Sie das Geheimnis sofort, da Microsoft den Wert möglicherweise nur einmal anzeigt.

### 5. Aktivieren von SMTP AUTH

Die OAuth-Autorisierung allein reicht nicht aus, wenn SMTP AUTH für das Postfach deaktiviert ist.

Überprüfen Sie im Microsoft-365 Admin Center den betroffenen Benutzer.

Navigieren Sie ungefähr zu:

    Users
    → Active users
    → User
    → Mail
    → Manage email apps

Stellen Sie sicher, dass:

    Authenticated SMTP

aktiviert ist.

Exchange-Online-Richtlinien für die gesamte Organisation oder Microsoft-Sicherheitseinstellungen können SMTP AUTH ebenfalls deaktivieren.

Wenn der OAuth-Ablauf erfolgreich ist, SMTP jedoch weiterhin fehlschlägt, sollte diese Einstellung zu den ersten gehören, die überprüft werden.

Änderungen an Exchange- oder Postfacheinstellungen können einige Zeit benötigen, bis sie übernommen werden.

### 6. Joomla konfigurieren

Verwenden Sie:

    SMTP-Host:
    smtp.office365.com
    
    SMTP-Port:
    587
    
    SMTP-Sicherheit:
    STARTTLS
    
    SMTP-Authentifizierung:
    OAuth 2.0
    
    Absender-E-Mail-Adresse:
    user@example.com
    
    SMTP-Benutzername:
    user@example.com

Die **Absender-E-Mail-Adresse** und der **SMTP-Benutzername** sollten normalerweise identisch sein.

Die Verwendung einer anderen Absenderadresse kann zusätzliche Microsoft 365-Berechtigungen wie **Senden als** erfordern.

#### Microsoft 365 OAuth2-Client-ID

Verwenden Sie die:

    Anwendungs-ID (Client-ID)

aus der Entra-Anwendung.

#### Microsoft 365 OAuth2-Clientschlüssel

Verwenden Sie den **Wert** des Clientschlüssels.

#### Microsoft 365 OAuth2-Bereich

https://outlook.office.com/SMTP.Send offline_access

#### Microsoft 365 OAuth2-Autorisierungs-URL

Für eine Single-Tenant-Anwendung:

    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize

Ersetzen Sie `TENANT_ID` durch die Verzeichnis-ID (Mandanten-ID).

#### Microsoft 365 OAuth2-Token-URL

https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token

Verwenden Sie dieselbe Mandanten-ID.

### 7. Konto autorisieren

Speichern Sie die Joomla-Konfiguration.

Starten Sie die OAuth-Autorisierung.

Joomla leitet den Browser zu Microsoft weiter.

Melden Sie sich mit dem Konto an, das als

    SMTP-Benutzername

konfiguriert ist.

Bestätigen Sie die angeforderten Berechtigungen.

Microsoft leitet den Browser zurück zu Joomla.

Joomla tauscht anschließend den Autorisierungscode gegen OAuth-Token aus und speichert das Aktualisierungstoken.

Danach kann Joomla neue Zugriffstoken abrufen, ohne eine interaktive Anmeldung zu erfordern.

## Zusammenfassung für Google Gmail und Google Workspace

Für Gmail oder Google Workspace verwenden Sie:

    SMTP-Host:
    smtp.gmail.com
    
    SMTP-Port:
    587
    
    SMTP-Sicherheit:
    STARTTLS
    
    SMTP-Authentifizierung:
    OAuth 2.0
    
    Absender-E-Mail-Adresse:
    user@example.com
    
    SMTP-Benutzername:
    user@example.com
    
    OAuth2-Client-ID:
    <Google OAuth-Client-ID>
    
    OAuth2-Clientschlüssel:
    <Google OAuth-Clientschlüssel>
    
    OAuth2-Bereich:
    https://mail.google.com/
    
    OAuth2-Autorisierungs-URL:
    https://accounts.google.com/o/oauth2/v2/auth
    
    OAuth2-Token-URL:
    https://oauth2.googleapis.com/token

Registrieren Sie diese Weiterleitungs-URI für den Google OAuth-Client:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Der OAuth-Client muss den Anwendungstyp verwenden:

    Webanwendung

Abhängig von Zielgruppe, Veröffentlichungsstatus, Testbenutzerkonfiguration und angeforderten Bereichen muss die OAuth-Anwendung möglicherweise veröffentlicht oder anderweitig für den SMTP-Benutzer verfügbar gemacht werden.

Warten Sie nach einer Änderung der OAuth-Anwendungskonfiguration bis zu etwa einer Stunde, damit die Änderungen übernommen werden.

### Google-Übersicht

Die Google-Einrichtung besteht aus:

1.  Erstellen oder Auswählen eines Google Cloud-Projekts.
2.  Konfigurieren der Google Auth Platform / OAuth-Einwilligung.
3.  Konfigurieren des erforderlichen Gmail-Bereichs.
4.  Erstellen eines Web-OAuth-Clients.
5.  Konfigurieren der Joomla-Weiterleitungs-URI.
6.  Veröffentlichen der OAuth-Anwendung oder Bereitstellen für die vorgesehenen Benutzer.
7.  Falls erforderlich, Warten, bis Konfigurationsänderungen übernommen werden.
8.  Eingeben der OAuth-Clientinformationen in Joomla.
9.  Autorisieren des Gmail- oder Google Workspace-Kontos.

Änderungen an der Google-OAuth-Konfiguration, der Einwilligungskonfiguration, den Bereichen, der Testbenutzerkonfiguration oder der Anwendungsveröffentlichung werden möglicherweise nicht sofort wirksam. Warten Sie in manchen Fällen bis zu etwa einer Stunde, bevor Sie eine Konfiguration als fehlerhaft betrachten.

### 1. Google Cloud-Projekt erstellen oder auswählen

Öffnen Sie die Google Cloud Console.

Erstellen Sie ein neues Projekt oder wählen Sie ein vorhandenes Projekt aus, das für die Joomla-Installation vorgesehen ist.

Die OAuth-Konfiguration und die Anmeldedaten gehören zu diesem Projekt.

### 2. Google Auth Platform konfigurieren

Öffnen Sie:

    Google Auth Platform

Konfigurieren Sie Folgendes für die Anwendung:

    Branding
    Zielgruppe
    Datenzugriff

Konfigurieren Sie mindestens:

*   Anwendungsname
*   Support-E-Mail-Adresse
*   Entwicklerkontakt
*   Vorgesehene Zielgruppe

Für eine Google Workspace-Organisation kann eine Anwendung, die ausschließlich für Benutzer innerhalb der Organisation vorgesehen ist, normalerweise eine interne Zielgruppe verwenden.

Konfigurieren Sie für externe Anwendungen den geeigneten Veröffentlichungsstatus und die Testbenutzer.

### 3. Gmail-Bereich konfigurieren

Verwenden Sie für den Gmail-SMTP-OAuth-Zugriff:

    https://mail.google.com/

Dadurch wird der für die Gmail-SMTP-Authentifizierung erforderliche OAuth-Zugriff gewährt.

Der Bereich wird von Google als vertraulich oder eingeschränkt eingestuft, daher können zusätzliche Anforderungen zur Google-Verifizierung für öffentliche Anwendungen gelten.

Bei privater organisatorischer Nutzung, insbesondere mit Google Workspace, können andere Anforderungen gelten.

### 4. OAuth-Client erstellen

Öffnen Sie:

    Google Auth Platform
    → Clients

Erstellen Sie einen neuen OAuth-Client.

Wählen Sie:

    Webanwendung

Joomla ist eine serverseitige Webanwendung und erfordert einen Web-OAuth-Client.

### 5. Die Redirect-URI konfigurieren

Fügen Sie unter dem OAuth-Client die autorisierte Redirect-URI hinzu:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Verwenden Sie die exakte Joomla-URL.

Die vollständige Callback-URL muss registriert werden.

Die Registrierung nur von:

    https://www.example.com

ist nicht ausreichend.

### 6. Die Anwendung veröffentlichen oder aktivieren

Abhängig von der konfigurierten Zielgruppe und dem Typ des Google-Kontos muss die Anwendung möglicherweise veröffentlicht werden, oder Benutzer müssen explizit als Testbenutzer hinzugefügt werden.

Bevor Sie Probleme in Joomla untersuchen, überprüfen Sie, ob das für SMTP verwendete Konto tatsächlich zur Autorisierung der OAuth-Anwendung berechtigt ist.

Warten Sie nach Änderungen an:

*   Zielgruppe
*   Testbenutzern
*   angeforderten Bereichen
*   Veröffentlichungsstatus
*   OAuth-Client-Konfiguration

eine gewisse Zeit, damit die Änderungen übernommen werden.

In einigen Fällen kann dies bis zu etwa einer Stunde dauern.

### 7. Die OAuth-Anmeldedaten kopieren

Google stellt Folgendes bereit:

    Client-ID
    Client-Secret

Eine Google-Client-ID sieht normalerweise ähnlich aus wie:

    123456789012-example.apps.googleusercontent.com

Kopieren Sie beide Werte in Joomla.

Halten Sie das Client-Secret geheim.

### 8. Joomla konfigurieren

Verwenden Sie:

    SMTP-Host:
    smtp.gmail.com
    
    SMTP-Port:
    587
    
    SMTP-Sicherheit:
    STARTTLS
    
    SMTP-Authentifizierung:
    OAuth 2.0
    
    E-Mail-Adresse des Absenders:
    user@example.com
    
    SMTP-Benutzername:
    user@example.com

Die **E-Mail-Adresse des Absenders** und der **SMTP-Benutzername** sollten normalerweise identisch sein.

Die Verwendung einer anderen Absenderadresse kann zusätzliche Alias- oder Delegierungskonfigurationen in Google Workspace oder Gmail erfordern.

#### Google-OAuth2-Client-ID

Verwenden Sie die in Google Cloud erstellte OAuth-Client-ID.

#### Google-OAuth2-Client-Secret

Verwenden Sie das für den Google-OAuth-Client erstellte Secret.

#### Google-OAuth2-Bereich

https://mail.google.com/

#### Google-OAuth2-Autorisierungs-URL

https://accounts.google.com/o/oauth2/v2/auth

#### Google-OAuth2-Token-URL

https://oauth2.googleapis.com/token

### 9. Das Konto autorisieren

Speichern Sie die Joomla-Konfiguration.

Starten Sie die OAuth-Autorisierung.

Joomla leitet den Administrator zu Google weiter.

Melden Sie sich mit dem Gmail- oder Google-Workspace-Konto an, das als Folgendes konfiguriert ist:

    SMTP-Benutzername

Genehmigen Sie die angeforderte Gmail-Berechtigung.

Google leitet zurück zu Joomla.

Joomla tauscht den Autorisierungscode gegen OAuth-Tokens aus und speichert das Refresh-Token.

Das Refresh-Token wird anschließend verwendet, um neue kurzlebige Zugriffstokens anzufordern, wann immer eine SMTP-Authentifizierung erforderlich ist.

## Letzte Prüfung

Überprüfen Sie nach Abschluss der Einrichtung Folgendes:

*   Die SMTP-Authentifizierung ist auf `OAuth 2.0` eingestellt.
*   Die E-Mail-Adresse des Absenders stimmt mit dem SMTP-Benutzernamen überein.
*   Der SMTP-Benutzername stimmt mit dem autorisierten Postfach überein.
*   Die Client-ID ist korrekt.
*   Das Client-Secret ist korrekt.
*   Der Bereich stimmt mit dem Anbieter überein.
*   Die Autorisierungs-URL ist korrekt.
*   Die Token-URL ist korrekt.
*   Die Joomla-Callback-URL ist beim Anbieter exakt registriert.
*   Die OAuth-Anwendung ist für den betroffenen Benutzer aktiviert oder veröffentlicht.
*   Änderungen auf Anbieterseite hatten ausreichend Zeit, übernommen zu werden.
*   Joomla hat die OAuth-Autorisierung erfolgreich abgeschlossen.
*   Joomla hat ein Refresh-Token erhalten.
*   Eine Joomla-Test-E-Mail kann erfolgreich gesendet werden.

*Übersetzt von openai.com*