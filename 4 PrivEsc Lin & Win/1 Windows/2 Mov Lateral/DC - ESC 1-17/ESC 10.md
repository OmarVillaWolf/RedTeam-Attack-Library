# ADCS Attacks 

Tags: #Windows #PrivEsc #ESC #Linux #ADCS #ESC10 

# ESC10 - Weak Certificate Mappings

## ¿Por qué funciona?

* La vulnerabilidad está en la **configuración del DC**, no en el template → cómo mapea certificados a cuentas
* **Caso 1 (Kerberos)** → `StrongCertificateBindingEnforcement = 0` → el DC ignora el SID y mapea solo por UPN
* **Caso 2 (Schannel)** → `CertificateMappingMethods` incluye `0x4` (UPN) → LDAPS mapea por UPN aunque el certificado tenga SID
* Igual que ESC9: modificamos el UPN de una cuenta controlada → pedimos certificado → restauramos → autenticamos como la víctima

! Caso 2 permite apuntar a **cuentas de equipo** (ej. UPN = `DC$@dominio.local`) → shell LDAP como el DC → RBCD
! Funciona con **cualquier template** de autenticación (ej. `User`)

---

El DC está configurado con mapeos de certificados débiles que permiten asociar un certificado a una cuenta usando solo el UPN. Con control sobre una cuenta, se obtiene un certificado que el DC mapea a otro usuario o equipo.

Requisitos:
* **GenericWrite** / **WriteProperty** sobre una cuenta (para modificar su `userPrincipalName`)
* **Template** con EKU de autenticación e inscripción para esa cuenta (ej. `User`)
* **DC (al menos uno):**
  * `HKLM\SYSTEM\CurrentControlSet\Services\Kdc\StrongCertificateBindingEnforcement` = `0`
  * `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\Schannel\CertificateMappingMethods` incluye `0x4`

