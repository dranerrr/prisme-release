# prisme

un égaliseur de précision, par **drann**.
24 bandes, zéro latence calé sur l'analogique ou phase linéaire, EQ dynamique, mode **repair** (suppression des résonances), 220 presets.
VST3 · Audio Unit · CLAP · application autonome — Mac (Apple Silicon et Intel) et Windows.

## télécharger

Va dans **[Releases](../../releases/latest)** et prends le fichier de ton ordi :

| système | fichier | installation |
|---|---|---|
| Mac (macOS 11+) | `prisme-x.y.z-macOS.pkg` | double-clic → Continuer → Installer → mot de passe |
| Windows 10/11 (64 bits) | `prisme-x.y.z-Windows.exe` | double-clic → Suivant → Installer |

### si l'ordi bloque l'installateur

prisme n'est pas (encore) signé par Apple ni par Microsoft, c'est normal :

- **Mac** : « impossible de vérifier le développeur » → Réglages Système → Confidentialité et sécurité → en bas, **Ouvrir quand même**.
- **Windows** : « Windows a protégé votre ordinateur » → **Informations complémentaires** → **Exécuter quand même**.

## dans ton logiciel

- **Ableton Live** : Réglages → Plug-ins → active *Utiliser les dossiers système VST3* (et *Audio Units* sur Mac) → **Rescanner** (sur Mac, Option + Rescanner pour un scan complet). prisme est rangé sous **drann**.
- **Logic** : relance Logic → Audio Units → drann → prisme.
- **FL Studio / Reaper / Bitwig** : relance un scan des plugins.

Emplacements : Mac `/Library/Audio/Plug-Ins/` (VST3, Components, CLAP) · Windows `C:\Program Files\Common Files\VST3` et `…\CLAP`.

Tes presets perso sont dans *Musique / Prisme / Presets* (un fichier `.prisme` par preset).

## désinstaller

- **Mac** : supprime `prisme.vst3`, `prisme.component` et `prisme.clap` dans `/Library/Audio/Plug-Ins/`.
- **Windows** : Paramètres → Applications → prisme (drann) → Désinstaller.

---

© 2026 drann. Tous droits réservés. Ce dépôt ne contient que les installateurs.
