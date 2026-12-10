# Maloja for TOS 7 App Center

Packaging repository: **tos-maloja** — https://github.com/v3nel/tos-maloja

This tree builds two TerraMaster TOS 7 App Center Docker packages for [Maloja](https://github.com/krateng/maloja), a self-hosted music scrobble server that keeps your listening history and statistics. One archive per architecture, from the same sources: `x86_64` (AMD64) and `aarch64` (ARM64).

The packaging in this repository (Compose templates, language file, icon, build scripts and this README) is Copyright (c) 2026 Venel, under the MIT License in `LICENSE`. Maloja itself remains Copyright (c) Maloja contributors, GPL-3.0. This repository does not vendor the application. See `NOTICE`.

`publisher` in `config.ini` and `auth` in all 26 language sections are `Venel`. `help` stays the upstream issue tracker, https://github.com/krateng/maloja/issues. `official` stays https://github.com/krateng/maloja. No `TZ` value is set: the NAS decides the timezone (guide chapter 9, rule 7).

Pinned image, Docker Hub only: `krateng/maloja:3.2.12`.

| TOS architecture | OCI manifest |
|---|---|
| `x86_64` (linux/amd64) | `sha256:63ae7c5e8d1424d25eadc74e84a4e3a0e57989b97da8f6909e8ddbe8fc643bc2` |
| `aarch64` (linux/arm64) | `sha256:91f80ca61d6d0929eb5ee201de0a8905d63a2d45a2093c71cf697ca4659418dc` |

Host port `18099`, data in `./data`. The image starts an s6 init as root, which TOS forbids (verified: as `1000:1000` it stops on `/run belongs to uid 0`, and with a tmpfs `/run` on `s6-applyuidgid ... supplementary group list`). The Compose **bypasses the init** and runs the same command as the init service, `/venv/bin/python -m maloja run`, as `1000:1000`, with `MALOJA_HOST=0.0.0.0` (Maloja binds IPv6 by default and fails where IPv6 is disabled). `cap_drop: ALL`, `no-new-privileges`.

Build both archives and run the official self-test: `make`. Official self-test on 9 December 2026 (`TOSAppSelfTestingTool` 1.0.3), both archives and both source directories: **check passed, 1 warning** (`D16`: relative `./data` bind mount, a supported form per guide 9.3).

| Archive | SHA-256 |
|---|---|
| `dist/maloja_x86_64.tar.gz` | `a0b951cd68cc696bfe17c689fb4783f77117d10743843383783fe91a61082d34` |
| `dist/maloja_aarch64.tar.gz` | `90610a3d50bfb4682ea1f4d952507bddd76c66df719ede044653cd92a57c212a` |

The same sums are in `SHA256SUMS`. The build is reproducible. Not verified on a real TOS NAS: see the test table below.

---

# Paquet TOS 7 App Center pour Maloja

Paquet Docker pour le centre d'applications TerraMaster TOS 7 : [Maloja](https://github.com/krateng/maloja) (GPL-3.0), serveur de scrobbles musicaux auto-hébergé qui conserve votre historique d'écoute et vos statistiques. Deux archives, `x86_64` (AMD64) et `aarch64` (ARM64), à partir des mêmes sources.

Guide suivi : [terramaster-tos/tos-app-pkg-tools](https://github.com/terramaster-tos/tos-app-pkg-tools) **v2.7**, chapitres 8, 9, 15 et 16. Outil officiel : `TOSAppSelfTestingTool` **v1.0.3-beta**.

## Ce qui a été construit

Chaque archive contient exactement les quatre fichiers du chapitre 9.2 : `config.ini`, `maloja.lang` (26 langues), `maloja.svg` (icône originale, pas le logo amont) et `docker-compose.yml` (Compose 3.8, image épinglée par empreinte, utilisateur `1000:1000`, contrôle de santé).

| Chemin | Contenu |
|---|---|
| `package/templates/` | Modèles `config.ini` et `docker-compose.yml` |
| `package/common/` | Fichier de langue et icône |
| `package/x86_64/`, `package/aarch64/` | Arbres rendus |
| `image-lock.json` | Version et empreintes SHA-256 |
| `scripts/build.sh`, `Makefile` | Construction et contrôle |
| `dist/` | Archives, sommes SHA-256, rapports de l'outil officiel |
| `LICENSE` / `NOTICE` | MIT pour le packaging (Venel) ; Maloja reste GPL-3.0 |

L'identifiant est `maloja`. Catégories : `Audio_Video_Entertainment`, `Utilities`. Interface web sur le port `18099` : `path` = `http://${ip}:18099`, `open_path` = `true`, `x-app-meta` présent.

## Version épinglée

Image `krateng/maloja:3.2.12` (Docker Hub), index `sha256:ee3898b0b4e820a3153a27e08fa8e4a6d697b6d1b54b28339c57912942e59a40`, résolue le 9 décembre 2026. Chaque paquet épingle le manifeste de son architecture (tableau ci-dessus), pas l'index. L'étiquette `latest` n'est pas utilisée. L'image est basée sur LinuxServer : sans `USER`, son init `s6-overlay` exige root. Le Compose remplace `entrypoint` et `command` pour lancer directement `python -m maloja run` (le même appel que le service `svc-python` de l'init). Cela contourne l'init : tâches de maintenance ou crontab de l'image ne sont pas exécutées ; si une version future y ajoute des étapes nécessaires, il faudra le revoir.

## Construire

```bash
make
```

Le script télécharge `TOSAppSelfTestingTool_amd64` v1.0.3-beta (SHA-256 vérifié), régénère les arbres, produit des archives reproductibles et relance l'outil officiel.

## Installation et utilisation

1. Installer et activer **DockerEngine**, puis installer l'archive qui correspond au processeur (`uname -m` : `x86_64` ou `aarch64`).
2. Démarrer l'application : aucune préparation n'est nécessaire (`MALOJA_SKIP_SETUP=yes`).
3. Ouvrir `http://<ip-du-nas>:18099`.
4. **Avant de l'exposer**, définir un mot de passe administrateur et des clés d'API dans les réglages de Maloja : les statistiques sont lisibles par toute personne qui atteint le port.
5. Sauvegarder `./data` (base SQLite, configuration, clés).

Une application Docker n'est pas mise à jour par la plateforme (chapitre 9.6.2) : nouvelle version = désinstallation puis réinstallation. Les données sont conservées sauf si l'utilisateur coche la suppression.

## Données et droits

| Élément | Valeur |
|---|---|
| Utilisateur du conteneur | `1000:1000`, init `s6` contourné |
| Capacités | `cap_drop: ALL`, `no-new-privileges` |
| Données | `./data` vers `/data` (base, configuration, sauvegardes, images) |
| Réseau | port hôte `18099` vers le port conteneur `42010`, HTTP |
| Limites | 1 CPU, 512 Mo |
| Contrôle de santé | `wget` sur `/apis/mlj_1/serverinfo` |
| Absents | `privileged`, `network_mode: host`, `docker.sock`, `cap_add`, fuseau `TZ` |

Maloja peut recevoir des scrobbles de nombreux lecteurs (API compatible Last.fm et ListenBrainz) : créer une clé d'API dans ses réglages pour chaque source.

## Ce qui a été testé

| Test | Résultat |
|---|---|
| `TOSAppSelfTestingTool -c` sur les deux archives et les deux dossiers | **check passed**, 1 avertissement (`D16`, `./data`) |
| `docker compose config` sur le Compose rendu | Valide (Compose v5.7.1 ; clé `version` signalée obsolète, conservée car le chapitre 9 exige un Compose 3.8) |
| Image démarrée telle quelle en `1000:1000` | Échec : `s6-overlay: /run belongs to uid 0 ... lacking the privileges` (avec tmpfs `/run` : `s6-applyuidgid: unable to set supplementary group list`) |
| Lancement direct sans `MALOJA_HOST` | Échec : `Address family not supported by protocol` (IPv6 absent de ce Docker) |
| `x86_64`, Compose rendu | Conteneur `healthy`, UID 1000, `serverinfo` répond 200 (`healthy: true`), données créées en 1000:1000 |
| `aarch64` (**émulation QEMU**) | Conteneur `healthy`, UID 1000, `serverinfo` répond 200 |
| Réception de vrais scrobbles | **Non testé** |
| Installation réelle sur un NAS TOS 7 | **Non faite** : aucun NAS ni VM TOS disponible |

Avertissement `D16` de l'outil officiel : montage(s) relatif(s) `./data`, forme que le guide (chapitre 9.3) cite comme prise en charge. Les tests simulent le `chown` que la plateforme fait sur les dossiers montés ; le comportement réel de TOS n'a pas été vérifié.

## Liste de contrôle avant soumission (chapitre 16)

| Contrôle | État |
|---|---|
| `config.ini` JSON valide, champs exigés présents, `low_version` = `7.0` | Fait |
| `open_path: true`, `path` en `http://${ip}:18099`, `x-app-meta` présent | Fait |
| `depend` contient `DockerEngine` ; `relation` contient `docker` et `DockerEngine` | Fait |
| 26 langues, `name`/`auth`/`descript` non vides, UTF-8 sans BOM, LF | Fait |
| Icône SVG nommée comme l'identifiant, moins de 50 balises | Fait |
| Image Docker Hub épinglée par empreinte, pas de `latest`, pas de `ghcr.io` | Fait |
| Pas de root, `privileged`, réseau host ni `docker.sock` ; aucun secret dans le Compose | Fait |
| Aucun port système réservé | Fait |
| Dépôt public avec une Release contenant les deux archives | À faire par le propriétaire |
| Identifiant `maloja` libre sur le portail développeur | À vérifier par le propriétaire |
| Essai sur un vrai TOS 7 (x86_64 et aarch64) | À faire |
