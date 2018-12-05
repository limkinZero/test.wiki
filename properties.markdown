# Almis Web Engine - **[Configuration](configuration)**

## **Properties**

---

## Table of Contents

* **[Introduction](#introduction)**
* **[Basic properties](#basic)**
* **[Library properties](#library)**
* **[Email properties](#email-properties)**
* **[Numeric properties](#numeric)**
* **[Database properties](#database)**
* **[Security properties](#security)**
* **[Session properties](#basic)**
* **[Version properties](#basic)**
* **[Services properties](#basic)**
* **[Log4j2 properties](#basic)**

---

## Introduction

## Basic properties

## Library properties

## Email properties

| Property | Required | Definition | Type |
| -------- | :--------: | -------- | :--------: |
| mail.server | True | Configuration to be used | STRING |
| mail.debug | False | Execute email in debug mode | BOOLEAN |
| mail.localhost | False | Localhost for smtp server | STRING |
| mail.auth | True | Flag to specify if authentication is needed | BOOLEAN |
| mail.host | True | Email server host | STRING |
| mail.port | True | Email server port | INTEGER |
| mail.user | False | Email server username (Required if `authentication = true`) | STRING |
| mail.pass | False | Email server password (Required if `authentication = true`) | STRING |
| mail.tls | True | Flag to specify the usage of STARTTLS protocol | BOOLEAN |
| mail.ssl | True | Flag to specify the usage of SSL/TLS protocol | BOOLEAN |

> **Note:** If an error like `Could not connect to SMTP host: xxxxx:xx (javax.net.ssl.SSLException: Unrecognized SSL message, plaintext connection?)` appears, it means that we need to add the certificate authority that the email servier is using to the Java Certificate keystore.


## Numeric properties

## Database properties

## Security properties

## Session properties

## Version properties

## Services properties

## Log4j2 properties

