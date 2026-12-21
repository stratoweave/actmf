# Acton YANG to TMF640 and TMF633 Mapping

[![REUSE Compliance Check](https://github.com/stratoweave/actmf/actions/workflows/reuse-compliance.yml/badge.svg)](https://github.com/stratoweave/actmf/actions/workflows/reuse-compliance.yml)

`actmf` is an Acton library that maps YANG schemas and configuration data to
JSON for two TM Forum Open APIs.

- **TMF633 Service Catalog Management** derives service candidates and
  specifications from an annotated YANG schema.
- **TMF640 Service Activation and Configuration** converts service creation
  requests into YANG configuration edits and builds service responses from
  the current configuration and stored service metadata.

## Mapping services

Mark a YANG container or list with `tmf:cfs-service` for a customer-facing
service or `tmf:rfs-service` for a resource-facing service. Each list entry
represents a separate service instance. Each service owns the configuration
under its mapping root.
