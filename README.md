# 🚀 VSSIntegrityWatcher


**Ayi NEDJIMI Consultants - WinToolsSuite**

## Vue d'ensemble

VSSIntegrityWatcher est un outil de monitoring et d'audit du service Volume Shadow Copy Service (VSS) de Windows. Il permet de lister les snapshots, vérifier les providers, analyser les erreurs VSS, et humaniser les codes d'erreur complexes.


## Importance du service VSS

Le **Volume Shadow Copy Service** est crucial pour :
- **Sauvegardes système** : Permet la sauvegarde de fichiers en cours d'utilisation
- **Restauration de fichiers** : Point de récupération des données
- **Snapshots de VM** : Backup de machines virtuelles
- **Protection ransomware** : Les ransomwares ciblent souvent VSS pour empêcher la récupération


## ✨ Fonctionnalités principales

### 1. Lister les snapshots
Énumère tous les shadow copies présents sur le système :
- **Snapshot ID** : GUID unique du snapshot
- **Volume origine** : Volume source (C:\, D:\, etc.)
- **Date de création** : Horodatage précis
- **Provider** : GUID du provider VSS responsable
- **État** : Statut du snapshot (Créé, Préparé, Commité, etc.)

### 2. Vérifier les providers
Liste tous les providers VSS enregistrés :
- **Provider ID** : GUID du provider
- **Nom** : Nom du provider (Microsoft Software Shadow Copy Provider, etc.)
- **Version** : Version du provider
- **Type** : System, Software, ou Hardware
- **État** : Enregistré ou non

### 3. Monitorer les événements
Analyse le journal d'événements système pour détecter les erreurs VSS :
- **Event ID 8193** : Erreur de création de shadow copy
- **Event ID 8194** : Échec d'initialisation VSS
- **Event ID 36** : Erreur volsnap (driver VSS)

### 4. Humanisation des erreurs
Traduit les codes d'erreur HRESULT VSS en messages clairs :
- `VSS_E_PROVIDER_NOT_REGISTERED` → "Provider non enregistré"
- `VSS_E_INSUFFICIENT_STORAGE` → "Espace de stockage insuffisant"
- `VSS_E_BAD_STATE` → "Service dans un état incorrect"
- Et bien d'autres...

### 5. Export des données
- Export CSV UTF-8 avec BOM pour Excel
- Format : SnapshotID;Volume;Création;Taille;Provider;État


## Architecture technique

### Composants
1. **Interface graphique** : Win32 native avec ListView
2. **API VSS** : IVssBackupComponents pour interrogation VSS
3. **COM** : Initialisation COM multithreaded
4. **Event Log** : Windows Event Log API pour analyse des erreurs
5. **RAII** : AutoHandle pour gestion des handles
6. **Threading** : std::thread pour opérations longues

### Flux de fonctionnement

#### Listage des snapshots
```
1. CoInitializeEx (COM)
   ↓
2. CreateVssBackupComponents
   ↓
3. InitializeForBackup
   ↓
4. SetContext (VSS_CTX_ALL)
   ↓
5. Query (VSS_OBJECT_SNAPSHOT)
   ↓
6. Énumération via IVssEnumObject
   ↓
7. Extraction des propriétés (VSS_OBJECT_PROP)
   ↓
8. Affichage dans ListView
```

#### Listage des providers
```
1. CreateVssBackupComponents
   ↓
2. InitializeForBackup
   ↓
3. Query (VSS_OBJECT_PROVIDER)
   ↓
4. Énumération des providers
   ↓
5. Extraction des propriétés (type, nom, version)
```

#### Monitoring événements
```
1. EvtQuery sur Event Log System
   ↓
2. Filtrage : Provider=volsnap, EventID=8193/8194/36
   ↓
3. Ordre chronologique inversé (plus récents d'abord)
   ↓
4. Parsing XML des événements
   ↓
5. Affichage des erreurs détectées
```


## Compilation

### Prérequis
- Visual Studio 2017 ou plus récent avec les outils C++
- Windows SDK avec support VSS (vss.h, vswriter.h, vsbackup.h)

### Compilation automatique
```batch
go.bat
```

Le script :
1. Détecte automatiquement Visual Studio
2. Configure l'environnement de compilation
3. Compile avec les librairies VSS (vssapi.lib, ole32.lib, oleaut32.lib)
4. Propose de lancer l'exécutable

### Compilation manuelle
```batch
cl.exe /EHsc /O2 /W3 /std:c++17 /D UNICODE /D _UNICODE VSSIntegrityWatcher.cpp /link vssapi.lib ole32.lib oleaut32.lib wevtapi.lib comctl32.lib /OUT:VSSIntegrityWatcher.exe
```


## 🚀 Utilisation

### Interface graphique
1. **Lister Snapshots** : Énumère tous les shadow copies
2. **Monitorer Événements** : Analyse les erreurs VSS récentes
3. **Vérifier Providers** : Liste les providers enregistrés
4. **Exporter** : Sauvegarde les résultats au format CSV

### Privilèges requis
- **Administrateur** : Obligatoire pour accéder aux API VSS et Event Log
- Lancer l'outil en tant qu'administrateur (clic droit > "Exécuter en tant qu'administrateur")


## Logging

Tous les événements sont enregistrés dans :
```
%TEMP%\WinTools_VSSIntegrityWatcher_log.txt
```

Format des logs :
```
2025-10-20 14:30:45 | === VSSIntegrityWatcher démarré ===
2025-10-20 14:30:46 | Début listage snapshots VSS
2025-10-20 14:30:47 | Snapshots listés: 3
2025-10-20 14:31:02 | Début monitoring événements VSS
2025-10-20 14:31:03 | Événements VSS analysés: 5
2025-10-20 14:31:15 | Début listage providers VSS
2025-10-20 14:31:16 | Providers listés: 2
```


## Codes d'erreur VSS et leur signification

### Erreurs courantes

#### VSS_E_BAD_STATE (0x80042301)
**Cause** : Le service VSS est dans un état incorrect pour l'opération demandée
**Solution** : Redémarrer le service VSS (`net stop vss && net start vss`)

#### VSS_E_PROVIDER_NOT_REGISTERED (0x80042304)
**Cause** : Aucun provider VSS enregistré ou provider corrompu
**Solution** : Réenregistrer les providers via `vssadmin list providers`

#### VSS_E_INSUFFICIENT_STORAGE (0x8004231F)
**Cause** : Espace disque insuffisant pour créer un shadow copy
**Solution** : Libérer de l'espace ou augmenter la taille de stockage VSS

#### VSS_E_VOLUME_NOT_SUPPORTED (0x8004230C)
**Cause** : Le volume n'est pas supporté par VSS (ex: volumes FAT32)
**Solution** : Utiliser NTFS ou ReFS

#### VSS_E_OBJECT_NOT_FOUND (0x80042308)
**Cause** : Le snapshot demandé n'existe plus
**Solution** : Vérifier que le snapshot n'a pas été supprimé

#### E_ACCESSDENIED (0x80070005)
**Cause** : Permissions insuffisantes
**Solution** : Exécuter l'outil en tant qu'administrateur


## États des snapshots

### États normaux
- **VSS_SS_CREATED** : Snapshot créé avec succès
- **VSS_SS_PREPARED** : Snapshot préparé pour utilisation
- **VSS_SS_COMMITTED** : Snapshot validé et persistant

### États transitoires
- **VSS_SS_PREPARING** : En cours de préparation
- **VSS_SS_PROCESSING_COMMIT** : En cours de validation

### États problématiques
- Si un snapshot reste en état PREPARING ou PROCESSING trop longtemps, cela peut indiquer :
  - Un processus bloqué
  - Un problème de provider
  - Un manque de ressources


## Types de providers

### System Provider
- **Provider natif Windows**
- Intégré au système d'exploitation
- Utilisé par défaut pour les volumes système

### Software Provider
- **Provider tiers** (ex: éditeurs de backup)
- Implémentation logicielle de VSS
- Exemples : Veeam, Acronis, etc.

### Hardware Provider
- **Provider matériel** (ex: SAN, NAS)
- Utilise les capacités de snapshot matériel
- Performance optimale pour gros volumes


## 🚀 Cas d'usage

### 1. Détection d'attaque ransomware
Les ransomwares modernes suppriment les shadow copies pour empêcher la récupération.

**Scénario** :
```
1. Monitoring VSS actif
2. Ransomware exécute : vssadmin delete shadows /all /quiet
3. VSSIntegrityWatcher détecte la suppression via Event Log
4. Alerte générée avant chiffrement des fichiers
5. Intervention rapide possible
```

**Indicateurs** :
- Suppression soudaine de tous les snapshots
- Event ID 8194 en masse
- Absence de snapshots alors que la sauvegarde Windows est activée

### 2. Audit de configuration backup
Vérifier que les sauvegardes système sont correctement configurées.

**Scénario** :
```
1. Lister les snapshots existants
2. Vérifier la fréquence de création
3. Identifier les volumes sans protection
4. Valider la présence de providers
5. Rapport de conformité
```

### 3. Troubleshooting erreurs de sauvegarde
Diagnostiquer pourquoi les sauvegardes échouent.

**Scénario** :
```
1. Monitorer les événements VSS
2. Identifier les codes d'erreur spécifiques
3. Humaniser les erreurs pour compréhension
4. Appliquer les corrections appropriées
5. Vérifier la résolution
```

### 4. Vérification post-incident
Après une attaque ou un incident, vérifier l'intégrité VSS.

**Scénario** :
```
1. Audit complet des snapshots
2. Vérification des providers enregistrés
3. Analyse des événements d'erreur
4. Identification des anomalies
5. Restauration si nécessaire
```


## Commandes Windows équivalentes

### Lister les shadow copies
```batch
vssadmin list shadows
```

### Lister les providers
```batch
vssadmin list providers
```

### Supprimer les shadow copies (DANGER)
```batch
vssadmin delete shadows /all
```

### Créer un shadow copy
```batch
wmic shadowcopy call create Volume='C:\'
```

### Vérifier l'espace alloué VSS
```batch
vssadmin list shadowstorage
```


## Bonnes pratiques

### Pour les administrateurs
1. **Monitoring régulier** : Vérifier quotidiennement l'état des snapshots
2. **Rétention** : Définir une politique de rétention adaptée
3. **Espace disque** : Allouer suffisamment d'espace pour VSS (10-20% du volume)
4. **Alertes** : Configurer des alertes sur les erreurs VSS critiques
5. **Documentation** : Maintenir un inventaire des snapshots critiques

### Pour la sécurité
1. **Protection VSS** : Restreindre l'accès aux commandes vssadmin
2. **Audit** : Activer l'audit des opérations VSS
3. **Backup externe** : Ne pas se reposer uniquement sur VSS
4. **Test de restauration** : Tester régulièrement la restauration depuis snapshots
5. **Monitoring proactif** : Détecter les suppressions anormales


## Limitations

1. **Lecture seule** : L'outil ne crée/supprime pas de snapshots (audit uniquement)
2. **Taille snapshot** : VSS ne fournit pas directement la taille d'un snapshot
3. **Performance** : L'énumération peut être lente sur systèmes avec nombreux snapshots
4. **Privilèges** : Nécessite obligatoirement des droits administrateur
5. **API COM** : Dépendant de l'initialisation COM correcte


## Améliorations futures

- [ ] Création de snapshots depuis l'interface
- [ ] Suppression sélective de snapshots
- [ ] Calcul de la taille réelle des snapshots
- [ ] Alertes automatiques sur erreurs critiques
- [ ] Export JSON pour intégration SIEM
- [ ] Graphiques de tendance (nombre de snapshots dans le temps)
- [ ] Détection automatique de compromission VSS
- [ ] Restauration guidée depuis un snapshot


## Références

- [Volume Shadow Copy Service](https://docs.microsoft.com/en-us/windows-server/storage/file-server/volume-shadow-copy-service)
- [VSS API Reference](https://docs.microsoft.com/en-us/windows/win32/vss/volume-shadow-copy-api-portal)
- [VSS Error Codes](https://docs.microsoft.com/en-us/windows/win32/vss/volume-shadow-copy-api-return-codes)
- [Vssadmin Command Reference](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/vssadmin)


## Support

**Ayi NEDJIMI Consultants**
Pour toute question ou assistance technique.

- --

**Version** : 1.0
**Date** : 2025-10-20
**Licence** : Usage interne Ayi NEDJIMI Consultants


- --

<div align="center">

**⭐ Si ce projet vous plaît, n'oubliez pas de lui donner une étoile ! ⭐**

</div>

- --

<div align="center">

**⭐ Si ce projet vous plaît, n'oubliez pas de lui donner une étoile ! ⭐**

</div>

- --

<div align="center">

**⭐ Si ce projet vous plaît, n'oubliez pas de lui donner une étoile ! ⭐**

</div>

- --

<div align="center">

**⭐ Si ce projet vous plaît, n'oubliez pas de lui donner une étoile ! ⭐**

</div>

---

<div align="center">

**⭐ Si ce projet vous plaît, n'oubliez pas de lui donner une étoile ! ⭐**

</div>