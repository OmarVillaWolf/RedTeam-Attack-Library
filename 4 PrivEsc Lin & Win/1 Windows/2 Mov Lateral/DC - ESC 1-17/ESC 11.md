# ADCS Attacks 

Tags: #Windows #PrivEsc #ESC #Linux #ADCS #ESC11 

# ESC11 - NTLM Relay to ICPR (RPC)

## ¿Por qué funciona?

* La CA acepta peticiones por **RPC** (interfaz MS-ICPR) → es la interfaz que certipy usa por defecto
* Si la CA **no exige cifrado** en las peticiones RPC → acepta autenticación NTLM sin protección contra relay
* Igual que ESC8 pero por RPC en vez de HTTP → coerción + relay hacia la CA → certificado como la máquina coaccionada

! Útil cuando **Web Enrollment no está habilitado** pero la CA es vulnerable por RPC
! Mismo límite que ESC8 → no se puede hacer relay a la misma máquina

---

La CA no exige cifrado en las peticiones de certificados por RPC. Se puede hacer relay de una autenticación NTLM forzada hacia la interfaz RPC de la CA y obtener un certificado a nombre de la víctima.

Requisitos (todos deben cumplirse):
* **CA** → flag `IF_ENFORCEENCRYPTICERTREQUEST` deshabilitado (`Enforce Encryption for Requests: Disabled` en certipy)
* **NTLM** habilitado en el dominio
* **Coerción** posible contra la víctima
* **Template** que la víctima pueda inscribir con EKU de autenticación → `DomainController` / `Machine`

