# Kroki on TOS privacy policy

The NAS administrator operates Kroki and controls its network, Docker logs and access.

## Processing and storage

Kroki handles source text, diagram settings and requested output formats. It returns rendered documents or images and uses temporary files during processing. The package defines no persistent data volume. Clients control copies they save. Request or proxy logs can contain paths and operational details. A GET request can encode its diagram source in the path, so send private diagrams in the body.

## Sharing and external services

The API binds to NAS loopback. Diagram responses go to the requesting client. The standalone package uses the upstream secure mode to limit external includes and resources. A client may fetch linked resources if it later opens a rendered file that references them. Installation and updates can contact the TOS platform, GitHub Releases and Docker Hub.

## Retention and data requests

The administrator manages access, temporary runtime data and logs. Clients manage written outputs and source files. Leave private diagrams and credentials out of issue reports.
