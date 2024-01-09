##### Inhaltsverzeichnis  
[2.0.0 Migration](#2.0m1) 

# Before you start

The _Zeiterfassung_ needs ***Java 21 or later and a PostgreSQL 15.x or later***

<a name="2.0m1"/>

# 2.0.0 Migration

## Deprecation's from Zeiterfassung 1.x

Classes, methods and properties that were deprecated in Zeiterfassung 1.x have been removed in this release. Please ensure that you aren’t calling deprecated apis before upgrading.

## Configuration changes

Change:
* Remove `zeiterfassung.tenant.registration.rabbitmq.routing-key-deleted-two` - please use `zeiterfassung.tenant.registration.rabbitmq.routing-key-deleted-template` ([#472](https://github.com/urlaubsverwaltung/zeiterfassung/issues/472))
* Feedback Form is disabled now by default and must be enabled ([#499](https://github.com/urlaubsverwaltung/zeiterfassung/pull/499))
  ```yaml
  zeiterfassung:
    feedback:
      enabled: true
      email:
        to: <email-adress>
  ```
* Changed `zeiterfassung.security.oidc.claim-mapper: "group"` to `zeiterfassung.security.oidc.claim-mappers.group-claim.enabled: "true"`
* Changed `zeiterfassung.security.oidc.claim-mapper: "keycloak"` to `zeiterfassung.security.oidc.claim-mappers.resource-access-claim.enabled: "true"`