# ADCS Attacks 

Tags: #Windows #PrivEsc #ESC #Linux #ADCS #ESC14 

# ESC14 - Weak Explicit Certificate Mapping

## ¿Por qué funciona?

* El atributo `altSecurityIdentities` de una cuenta define **mapeos explícitos** de certificados → el DC acepta esos certificados como esa cuenta
* **Escenario A** → tenemos escritura sobre `altSecurityIdentities` de la víctima → agregamos un mapeo hacia un certificado que nosotros tenemos → autenticamos como la víctima
* **Escenarios B/C/D** → la víctima ya tiene un **mapeo débil** (ej. por email `X509RFC822` o por Issuer+Subject) → manipulamos los atributos de otra cuenta controlada para que su certificado coincida con ese mapeo

! Los mapeos fuertes (`X509IssuerSerialNumber`, `X509SKI`, `X509SHA1PublicKey`) no son abusables sin control del atributo
! Enumerar `altSecurityIdentities` en usuarios privilegiados

---

El mapeo explícito de certificados de una cuenta (`altSecurityIdentities`) es débil o modificable. Esto permite que un certificado controlado por el atacante sea aceptado como la cuenta víctima.

Requisitos (al menos uno):
* **Escritura** sobre `altSecurityIdentities` de la víctima
* **Víctima con mapeo débil** (`X509RFC822`, `X509IssuerSubject`, `X509SubjectOnly`) + control sobre atributos de otra cuenta (ej. `mail`) para que su certificado coincida
* **Template** con EKU de autenticación e inscripción para la cuenta controlada

