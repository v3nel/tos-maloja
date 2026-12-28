# Privacy policy — Maloja for TerraMaster TOS 7

Last updated: 2026-12-28. This policy covers the TOS 7 package of Maloja published by Venel (https://github.com/v3nel/tos-maloja). The package runs the upstream application (https://github.com/krateng/maloja) on your own NAS.

## 1. Who is responsible (Data Controller)

The package is self-hosted. You, the owner of the NAS, are the only controller of the data the application stores. The package author (Venel) does not run any server for this app and receives no data from your installation: no telemetry, no analytics, and no crash reports are added by the package.

## 2. What is stored, and where (Data Flow)

All data stays on your NAS, under the application data folder (`/Volume1/DockerAppData/maloja`):

- Listening history (scrobbles), charts, artist/track rules, cached artwork, API keys (<code>apikeys.yml</code>), and hashed admin credentials (<code>auth/auth.sqlite</code>).

## 3. Retention period

All data is kept on your NAS under /Volume1/DockerAppData/maloja for as long as you keep the application or until you delete it. Uninstalling the app keeps this folder unless you choose to delete the application data in the App Center; when you do, it is permanently removed.

## 4. Your rights & self-service procedure (Access, Rectification, Export, Deletion)

Because all data is stored locally on your own NAS, you can exercise every data subject right directly without contacting a third party (GDPR Articles 15–21 where applicable):

- **Access**: Open the application web UI or browse `/Volume1/DockerAppData/maloja` via the TOS File Manager to inspect all stored files and records.
- **Rectification (Correction)**: Edit or update records directly inside the application UI, or edit configuration files under `/Volume1/DockerAppData/maloja`.
- **Portability (Export)**: Export data from the application UI (where supported) or copy the `/Volume1/DockerAppData/maloja` folder via the TOS File Manager or NAS backup tools.
- **Erasure (Deletion)**: Delete individual items inside the application UI, or erase all application data via App Center → Maloja → Uninstall → "Delete application data" (or delete `/Volume1/DockerAppData/maloja` in File Manager).

If other users access your NAS instance, you (the NAS administrator) are responsible for responding to their rights requests.

## 5. Security measures

- API key and admin password are generated silently on first start with <code>umask 077</code>, <code>chmod 700 /data/auth</code>, and <code>chmod 600</code> on secret files; zero secrets are logged to stdout.
- Container hardening: runs as non-root UID:GID, `cap_drop: [ALL]`, `no-new-privileges:true`, `init: true`, no `--privileged`, no `network_mode: host`, and restrictive file permissions (`0700`/`0600`) on generated secrets/config.
- Keep the NAS and this app updated, use strong passwords, and do not expose the port to the Internet without a reverse proxy with HTTPS.

## 6. Third-party APIs & data sharing

The TOS 7 package itself shares no data with any third party. Outbound network connections and third-party APIs used by the application:

- Maloja runs locally by default. If you optionally configure Last.fm, Spotify, or TheAudioDB API keys in <code>settings.ini</code>, Maloja queries those services solely to fetch artist/album artwork.

*(If no external services are listed above, the application operates 100% locally with zero third-party API calls or external data transfers.)*

## 7. Deletion channel and contact

- **Deletion channel**: App Center → Maloja → Uninstall → choose to delete the application data, or delete the folder `/Volume1/DockerAppData/maloja` in the TOS File Manager.
- **Package or policy questions**: Open an issue at https://github.com/v3nel/tos-maloja/issues (no account data is needed; do not post personal data).
- **Upstream application support**: https://github.com/krateng/maloja/issues

## Résumé en français

Toutes les données restent localement sur votre NAS, dans `/Volume1/DockerAppData/maloja`. L'auteur du paquet ne reçoit aucune donnée (aucune télémétrie). Conservation : jusqu'à suppression par vos soins. Vos droits (accès, rectification, export, suppression) s'exercent directement via l'interface de l'app ou le gestionnaire de fichiers TOS. Partage tiers : aucun par le paquet (voir section 6 pour les connexions réseau de l'application). Suppression : désinstaller l'app en cochant la suppression des données, ou supprimer le dossier. Contact : https://github.com/v3nel/tos-maloja/issues
