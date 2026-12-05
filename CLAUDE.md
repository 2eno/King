# King

Android-Spiel (Java) für Joschka, angelehnt an "King of Tokyo": Würfeln (6 Würfel),
Energie/Leben/Angriff, Tokyo besetzen, Multiplayer über Google Play Games.
Keine README vorhanden; Zweck aus dem Code abgeleitet. Sprache: Deutsch (Code/Strings teils Englisch).

## Build / Test
- Build: `./gradlew build` (Android Gradle Plugin 3.0.1, Gradle 4.1, compileSdk 27)
- Test: `./gradlew test` (keine Testdateien vorhanden)
- Geprüft auf der VM (JDK 21): schlägt fehl mit "Could not determine java version from '21.0.13.1'" (Gradle 4.1 kennt nur JDK <= 8/9). Braucht JDK 8 oder Wrapper-Upgrade (Absprache mit Zeno).
- Auf der Agenten-VM Gradle immer mit
  `ANDROID_HOME=$HOME/.local/opt/android-sdk flock /tmp/agentops-gradle.lock timeout 1800 ./gradlew --no-daemon <task>`
- Das Build-Setup ist alt (jcenter, Support Library, GMS 11.6.2); neuere JDKs/AGP
  können Probleme machen. Build-Probleme melden, nicht eigenmächtig Toolchain upgraden.

## Struktur
- `king/` – einziges Gradle-Modul (Android-App, applicationId `dev.eno2.king`)
- `king/src/main/java/eu/zipf/zeno/kingo/` – Spiellogik und UI-Code
  - `MainActivity.java` – Activity, Google-Play-Games-Anmeldung, Multiplayer, UI (~1000 Zeilen)
  - `Game`, `LocalPlayer`, `Dice`, `Die`, `Tokyo`, `Card`, `UpdateUI` – Spielmodell
  - `Test.java` – auskommentierte Konsolen-Spielvariante, kein Unit-Test
- `king/src/main/res/` – Layouts, Drawables, Strings
- `king/build/` – versehentlich eingechecktes Build-Output (nicht von Hand bearbeiten)

## Harte Regeln
- Nie ändern ohne ausdrücklichen Auftrag: `applicationId`, Manifest (Berechtigungen,
  Package `eu.zipf.zeno.kingo.bc`), `app_id` in `res/values/ids.xml` (Google Play Games),
  `versionCode`/`versionName`, Release-/Proguard-Konfiguration, Signing/Keystores.
- Keine Secrets, Keystores oder `local.properties` committen.
- Nichts unter `king/build/` bearbeiten; neue Build-Artefakte nicht committen.
- Java-Paket `eu.zipf.zeno.kingo` und Manifest-Package sind bewusst verschieden; nicht angleichen.
- Kleine, gezielte Änderungen; Spielregeln (Würfel, Tokyo, Punkte) nicht stillschweigend ändern.
