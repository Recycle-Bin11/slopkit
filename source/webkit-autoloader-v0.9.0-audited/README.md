# WebKit Autoloader 0.9.0 — audited build

Modified build from itsPLK v0.9.0, reviewed and compiled on 2026-12-07 (Guatemala).
No evidence of malware or hidden external telemetry was found in the reviewed
paths. Static review is not a guarantee of malware absence; no physical PS5 test
or real-console packet capture has been performed.

- [Installer](../../payloads/webkit-autoloader-installer_v0.9.0-audited.elf)
- [SHA-256](../../payloads/webkit-autoloader-installer_v0.9.0-audited.elf.sha256)
- [Full audit and limitations (Spanish)](AUDITORIA-v0.9.0.txt)
- [Source bundle](fuentes-v0.9.0-audited.zip)
- [Exact revisions, source hashes and embedded asset verification](verificacion-v0.9.0.json)

SHA-256: `0a5167b1b8a2091fcca37b791a640b4a3a33bb2319d87659d51cafae7642fd7f`

The installed chain works from local resources without Internet. Opening the
manager does not automatically refresh external catalogs, icons, README files or
CDN emoji. Explicit catalog refresh, adding a source and payload install/update
can contact the Internet, using verified HTTPS and mandatory matching SHA-256
for remote payloads. This is not an Internet-disabled build.

The temporary installer and elfldr are restricted to loopback. elfldr remote URI
downloads are disabled. Payload Manager retains its LAN administration interface
on port 8084, without user authentication. Its own automatic replacement and
self-update are disabled to retain the reviewed manager. Arbitrary payloads a
user chooses to run are outside this audit.

The source ZIP contains pinned upstream sources, final changes, patches, build
logs, SDK source and audit tools. npm packages are reproduced with `npm ci` from
the supplied lockfile. The Windows build tools/scripts contain local paths that
must be adapted on another machine. Runtime library versions and the limits of
dependency review are recorded in the audit report. All original licenses are
preserved; this modified distribution is GPL-3.0.
