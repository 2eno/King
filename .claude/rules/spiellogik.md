---
paths:
  - "king/src/main/java/**/*.java"
---
# Java-Code
- Paket `eu.zipf.zeno.kingo`, Java-Sprachlevel des Android-Plugins 3.0.1 (Java 7/8-Features nur, wenn bereits im Code genutzt).
- Spielmodell (`Game`, `LocalPlayer`, `Dice`, `Tokyo`) greift teils statisch auf `MainActivity.mParticipants` zu; Änderungen daran auf Multiplayer-Auswirkungen prüfen.
- `Test.java` ist ein auskommentierter Konsolen-Test, kein JUnit; nicht als Testsuite behandeln.
