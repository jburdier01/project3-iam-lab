# Project 3 - Infrastructure Automation and IAM Lab

## Objective

Build an Ubuntu-based infrastructure automation and identity lab using Docker containers for Keycloak, OpenLDAP, and phpLDAPadmin.

## Environment

* ESXi Hypervisor
* Cisco Switch (VLAN segmentation)
* VLAN 10 Management Network
* Ubuntu Server: 10.10.10.60

## Services Deployed

* Keycloak (IAM)
* OpenLDAP (Directory Services)
* phpLDAPadmin (LDAP GUI)

## Access

* Ubuntu SSH: `ssh
* Keycloak: http://10.10.10.60:8080
* phpLDAPadmin: http://10.10.10.60:8081

## What I Configured

* VLAN setup on Cisco switch
* Trunk port between switch and ESXi
* ESXi port group configuration
* Ubuntu VM deployment
* Docker & Docker Compose installation
* Keycloak + LDAP deployment

## Troubleshooting Highlights

* Fixed VLAN tagging vs native VLAN mismatch
* Restored ESXi management connectivity
* Diagnosed Layer 2 vs Layer 3 issues
* Resolved Docker container conflicts
* Re-established SSH and network access

## Outcome

Successfully built a working IAM lab environment with segmented networking and containerized services, accessible across the management network.
