# ADCS Attacks 

Tags: #Windows #PrivEsc #ESC #Linux #ADCS #ESC17 

# ESC17 - Server Authentication with Enrollee Supplies Subject

## ¿Por qué funciona?

* El template tiene EKU **Server Authentication** y permite definir el **subject/SAN** → certificados TLS para **cualquier hostname**
* El certificado está firmado por la CA del dominio → los clientes del dominio **confían** en él
* Combinado con una posición de **MitM** (ADIDNS, ARP, DHCPv6/mitm6) → suplantamos un servidor legítimo (LDAPS, HTTPS, WSUS) con un certificado válido
* Los clientes se conectan sin advertencias de certificado → interceptamos credenciales o tráfico, o hacemos relay

! No da autenticación directa en el dominio → es un **habilitador de MitM**
! Certipy lo marca con "Other prerequisites may be required" → se necesita una forma de redirigir el tráfico

---

El template permite emitir certificados de servidor (TLS) para cualquier nombre. Junto con una técnica de MitM, permite suplantar servicios legítimos del dominio con un certificado de confianza.

Requisitos (todos deben cumplirse):
* **Extended Key Usage** → `Server Authentication`
* **Enrollee Supplies Subject** → `True`
* **Enrollment Rights** → un grupo al que pertenecemos
* **Requires Manager Approval** → `False`
* **Posición de MitM** → ADIDNS poisoning, ARP spoofing, mitm6, etc.

