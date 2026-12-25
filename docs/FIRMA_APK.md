# Firma stabile dell'APK

Da fare una sola volta, sul tuo PC. Conserva il file `clima.jks` e la password: senza, non potrai aggiornare l'app installata.

    keytool -genkeypair -v -keystore clima.jks -alias clima -keyalg RSA -keysize 4096 -validity 10000
    base64 -w0 clima.jks        # macOS: base64 -i clima.jks

In GitHub: Settings → Secrets and variables → Actions, aggiungi `CLIMA_KEYSTORE_B64`, `CLIMA_KEYSTORE_PASSWORD`, `CLIMA_KEY_ALIAS` (`clima`).

Non caricare mai il keystore nel repository. Il primo passaggio alla nuova firma richiede di disinstallare la vecchia app, quindi di recuperare di nuovo le chiavi V3.
