# Lab 9 – Analyse Dynamique et Audit d'Exposition Mobile (Drozer)

## Résumé exécutif
Ce laboratoire porte sur l'audit dynamique de sécurité de l'application **VulnerableApp** en utilisant l'outil **Drozer**. L'objectif est d'explorer la surface d'attaque dynamique (IPC - Inter-Process Communication) pour identifier les composants Android exposés (Activities, Services, Receivers, Providers) et évaluer les failles de protection selon les standards **OWASP MASVS**.



[Image of Android app architecture diagram]


---

## 1. Environnement de travail
La préparation de l'environnement a été réalisée conformément aux consignes :
* **Émulateur :** Android AVD configuré.
* **Outils :** Drozer Agent installé (`drozer-agent.apk`).
* **Port Forwarding :** Canal sécurisé établi via `adb forward tcp:31415 tcp:31415`.

![Console Drozer connectée](screenshots/drozer_connection.png)

---

## 2. Cartographie des composants
L'analyse dynamique a permis d'extraire la surface d'exposition de `com.example.vulnerableapp`.

| Type de composant | Nom | Exporté | Protection |
| :--- | :--- | :--- | :--- |
| Activity | LoginActivity | Oui | Aucune |
| Activity | UserProfileActivity | Oui | Permission |
| Service | DataSyncService | Oui | Aucune |
| Receiver | BootReceiver | Oui | Aucune |
| Provider | UserDataProvider | Oui | Lecture/Écriture |

![Résultat cartographie](screenshots/mapping_composants.png)

---

## 3. Analyse des protections et Risques
L'analyse des permissions et du manifeste (`app.package.manifest`) a mis en évidence des faiblesses critiques :

* **Activités exposées :** Risque de contournement d'authentification (bypass de `LoginActivity`).
* **Content Providers :** Risque de fuite de données utilisateur via des accès non autorisés (URI accessibles sans permission).
* **Services/Receivers :** Risque d'exécution de code ou d'actions malveillantes par des applications tierces (Injections d'intents).



---

## 4. Triage et Mapping OWASP
Les vulnérabilités ont été priorisées selon leur sévérité et mappées au standard **MASVS** :

| ID | Vulnérabilité | Sévérité | Mapping MASVS |
| :--- | :--- | :--- | :--- |
| V1 | LoginActivity exportée | Élevée | MSTG-PLATFORM-1 |
| V2 | UserDataProvider non protégé | Critique | MSTG-STORAGE-2 |
| V3 | DataSyncService exporté | Moyenne | MSTG-PLATFORM-2 |

---

## 5. Remédiations Stratégiques
Pour sécuriser l'application, les mesures suivantes sont préconisées :
1. **Désactivation de l'export :** Passage systématique à `android:exported="false"` pour les composants internes.
2. **Protection par Permission :** Implémentation de permissions personnalisées avec `protectionLevel="signature"`.
3. **Validation des Intents :** Mise en place d'une validation rigoureuse des paramètres entrants dans les `onReceive()` et `onStartCommand()`.

---

## 6. Structure des Preuves
Le dossier `/preuves/` contient l'intégralité des traces de l'audit :
```text
/preuves/
  ├── activities/   # Exports & Risques
  ├── services/     # Logs d'exposition
  ├── receivers/    # Analyse du BootReceiver
  ├── providers/    # Découverte d'URIs
  └── manifest/     # Analyse du Manifeste