# ADCS Attacks 

Tags: #Windows #PrivEsc #ESC #Linux #ADCS #ESC2 

# ESC 2 - Any Purpose / No EKU Template
## ¿Por qué funciona?

* Un certificado con EKU **Any Purpose** sirve para **cualquier uso** → incluye Client Authentication y Certificate Request Agent
* El DC lo acepta en **PKINIT** igual que uno de Client Auth → autenticación como el usuario del certificado
* Como también funciona como **Enrollment Agent**, permite pedir certificados **a nombre de otros usuarios** (camino de ESC3)
* Un template **sin EKU** genera un certificado de **Subordinate CA** → puede firmar certificados nuevos (no sirve directo para auth en el dominio porque esa CA no está en NTAuth)

! Si además tiene `Enrollee Supplies Subject: True` → se explota igual que ESC1
! Si no → usar el certificado como Enrollment Agent contra otro template (ej. `User`, schema v1)

---

El template tiene EKU **Any Purpose** o **ningún EKU**. El certificado emitido puede usarse para cualquier fin, incluido autenticarse en el dominio o pedir certificados en nombre de otros usuarios.

Requisitos (todos deben cumplirse):
* **Enrollment Rights** → un grupo al que pertenecemos
* **Extended Key Usage** → `Any Purpose` (OID `2.5.29.37.0`) o vacío
* **Requires Manager Approval** → `False`
* **Authorized Signatures Required** → `0`
* **Enabled** → `True`

## Enumeración General

```bash
# Sincronizar el reloj con el DC
❯ sudo timedatectl set-ntp off 
❯ sudo ntpdate -u IP_DC
```

```bash 
# Buscar certificados vulnerables 
❯ certipy-ad find -u 'user' -p 'P@$$w0rd123!' -dc-ip IP_DC -vulnerable -stdout

Donde se obtiene:
	- CA Name 
	- Template Name  
	- Enrollment Rights -> (Quién puede solicitar el certificado directamente)

# En el comando Find se obtiene algo similar 
NOTA:
	[*] Checking web enrollment for CA 'Orion-CA' @ 'COMET.orion.local'

Donde:
	Certificate Authorities
	    CA Name     : Orion-CA            → -ca
	    DNS Name    : COMET.orion.local   → -target

Paso 0:
# Obtener el SID
❯ certipy-ad account -u user@domain.local -p 'P@$$w0rd123!' -dc-ip IP_DC -user administrator read
```

## ESC 2 - Forma1: Directa 

```bash 

```