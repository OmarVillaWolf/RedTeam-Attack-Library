# ADCS Attacks 

Tags: #Windows #PrivEsc #ESC #Linux #ADCS #ESC16 

# ESC16 - Security Extension Disabled on CA

## ¿Por qué funciona?

* La CA tiene **deshabilitada globalmente** la extensión de seguridad (SID) → `1.3.6.1.4.1.311.25.2` en `DisableExtensionList`
* **Todos** los certificados que emite salen sin SID → es como ESC9 pero aplicado a **todos los templates**
* Con GenericWrite sobre una cuenta → cambiamos su UPN al de la víctima → pedimos certificado con cualquier template de autenticación → restauramos UPN → autenticamos como la víctima
* También puede combinarse con **ESC6** (SAN arbitrario) → sin SID que lo contradiga

! Igual que ESC9 → requiere que el DC **no** esté en full enforcement (`StrongCertificateBindingEnforcement` ≠ `2`)

---

La CA está configurada para no incluir la extensión de seguridad con el SID en ningún certificado. Cualquier template de autenticación queda expuesto a ataques de mapeo débil por UPN.

Requisitos (todos deben cumplirse):
* **CA** → extensión `1.3.6.1.4.1.311.25.2` en `Disabled Extensions`
* **Template** con EKU de autenticación e inscripción para nosotros (ej. `User`)
* **GenericWrite** / **WriteProperty** sobre una cuenta (para modificar su UPN), **o** ESC6 en la misma CA
* **DC** → `StrongCertificateBindingEnforcement` ≠ `2`

