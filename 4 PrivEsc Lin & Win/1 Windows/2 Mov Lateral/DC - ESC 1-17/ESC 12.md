# ADCS Attacks 

Tags: #Windows #PrivEsc #ESC #Linux #ADCS #ESC12 

# ESC12 - Shell Access to CA with YubiHSM

## ¿Por qué funciona?

* Algunas CAs guardan su llave privada en un **YubiHSM2** (módulo de hardware) en lugar del disco
* Para usar el HSM, la CA necesita una **contraseña de autenticación** → se guarda en el **registro en texto claro**
* Cualquier usuario con **shell en el servidor de la CA** (aunque sea sin privilegios) puede usar el HSM con esa contraseña
* Con acceso a la llave de la CA → **firmar certificados** para cualquier usuario (Golden Certificate)

! No requiere ser admin local del servidor de la CA → basta con un shell
! Escenario poco común → solo aplica si la CA usa YubiHSM

---

La llave privada de la CA está en un YubiHSM2 y la contraseña para usarlo está en el registro del servidor. Un usuario con acceso al servidor de la CA puede usar la llave para forjar certificados.

Requisitos (todos deben cumplirse):
* **CA** usa **YubiHSM2** (Key Storage Provider de Yubico)
* **Contraseña del HSM** en el registro → `HKLM\SOFTWARE\Yubico\YubiHSM\AuthKeysetPassword`
* **Shell** en el servidor de la CA (cualquier usuario)

