# ADCS Attacks 

Tags: #Windows #PrivEsc #ESC #Linux #ADCS #ESC13 

# ESC13 - Issuance Policy with OID Group Link

## ¿Por qué funciona?

* Un template puede tener una **Issuance Policy** (identificada por un OID)
* Ese OID puede estar **ligado a un grupo de AD** con el atributo `msDS-OIDToGroupLink`
* Al autenticarnos con un certificado que tiene esa policy → el DC nos **agrega a ese grupo** en el ticket Kerberos (PAC)
* Obtenemos los **privilegios del grupo** sin ser miembro real

! El grupo ligado debe ser **Universal** y estar **vacío** (requisito de Microsoft para el link)
! Revisar qué permisos tiene el grupo en BloodHound → ahí está el valor del ataque

---

El template tiene una issuance policy ligada a un grupo de AD. Al autenticarse con el certificado, el usuario recibe los privilegios de ese grupo en su ticket Kerberos.

Requisitos (todos deben cumplirse):
* **Enrollment Rights** → un grupo al que pertenecemos
* **EKU de autenticación** → `Client Authentication`
* **Issuance Policies** → OID con `msDS-OIDToGroupLink` hacia un grupo (`Linked Groups` en certipy)
* **Requires Manager Approval** → `False`
* **Authorized Signatures Required** → `0`
* **Grupo ligado** → Universal y vacío

