# ADCS Attacks 

Tags: #Windows #PrivEsc #ESC #Linux #ADCS #ESC15 

# ESC15 - EKUwu / Application Policy Injection (CVE-2024-49019)

## ¿Por qué funciona?

* En templates **schema v1** con `Enrollee Supplies Subject`, la CA permite incluir **Application Policies** en la petición
* Las Application Policies **tienen prioridad** sobre el EKU del template → aunque el template sea solo `Server Authentication`
* Inyectamos `Client Authentication` → certificado usable para autenticar en **Schannel (LDAPS)** como cualquier usuario
* O inyectamos `Certificate Request Agent` → certificado de agente → camino de **ESC3** → PKINIT

! Parcheado en noviembre 2024 (CVE-2024-49019) → solo funciona en entornos sin parchear
! Con `Client Authentication` normalmente funciona en Schannel, no en PKINIT → usar `-ldap-shell`

---

Un template schema v1 que permite definir el subject acepta Application Policies arbitrarias en la petición. Esto permite convertir un certificado que no es de autenticación en uno que sí lo es.

Requisitos (todos deben cumplirse):
* **Schema Version** → `1`
* **Enrollee Supplies Subject** → `True`
* **Enrollment Rights** → un grupo al que pertenecemos
* **Requires Manager Approval** → `False`
* **CA sin parche** de CVE-2024-49019

