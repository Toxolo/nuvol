# Opcions per allotjar el backend (Node.js + Express)

La nostra aplicació multimèdia consta de dues aplicacions:
- **Frontend**: un reproductor de vídeo en Flutter.
- **Backend**: una API Express que serveix informació i vídeos.

Actualment el backend funciona en local, però per fer-lo accessible a altres dispositius cal allotjar-lo en algun servei d’Internet. A continuació s’analitzen diverses opcions reals.

---

## 1. Hosting web tradicional

### Quin tipus de hosting ofereixen i si són compatibles amb Node.js?
Els hostings tradicionals estan pensats per a:
- PHP  
- WordPress  
- MySQL  
- Arxius estàtics  

La majoria **no són compatibles amb Node.js**, o si ho són, tenen restriccions molt fortes i no estan dissenyats per a aplicacions que necessiten processos persistents.

### Limitacions habituals
- Recursos molt limitats (CPU i RAM).
- No permeten processos en execució contínua (com Express).
- No permeten instal·lar dependències del sistema.
- Limitacions de mida i velocitat de transferència.
- Impossible configurar ports, firewall o serveis addicionals.
- Mala gestió de vídeos grans o streaming.

### Quan és una mala idea usar-los per un backend de vídeo?
- Quan el backend serveix fitxers grans.
- Quan necessites streaming de vídeo o `range requests`.
- Quan necessites Node.js funcionant 24/7.
- Quan preveus un nombre moderat o alt d’usuaris.

**Conclusió:** No és adequat per a un backend Express que serveix vídeo.

---

## 2. VPS (Servidor Virtual Privat)

### Què és un VPS?
Un VPS és un servidor virtual amb:
- Un sistema operatiu complet (normalment Linux).
- Accés root.
- Possibilitat d’instal·lar Node.js, Docker, Nginx, etc.

És com tindre un servidor personalitzat però més barat i escalable.

### Proveïdors coneguts
- Hetzner  
- OVH  
- Ionos  
- Linode  
- DigitalOcean  
- Vultr, Scaleway, AWS Lightsail  

### Responsabilitats si utilitzes un VPS
En un VPS **tu ets l’administrador**, per tant has de gestionar:

**Seguretat**
- Configurar firewall (UFW).
- Activar SSH segur.
- Instal·lar certificats HTTPS amb Let’s Encrypt.

**Instal·lació i configuració**
- Node.js  
- Nginx / Caddy  
- PM2 o Docker  
- Base de dades  

**Manteniment**
- Actualitzacions del sistema.
- Monitorització (CPU, RAM, disc).
- Escalabilitat segons el creixement del projecte.

**Avantatge:** control total, bon preu, ideal per APIs i vídeos.  
**Inconvenient:** requereix coneixements tècnics.

---

## 3. Servidors dedicats

### Diferència entre VPS i servidor dedicat
| Aspecte | VPS | Servidor dedicat |
|--------|------|------------------|
| Hardware | Compartit (virtual) | Exclusiu (físic només per a tu) |
| Preu | Baix-mitjà | Alt |
| Rendiment | Bo | Molt alt i constant |
| Control | Alt | Total |
| Escalabilitat | Mitjana | Reduïda (hardware fix) |

### Quan és necessari un servidor propi?
- Si tens milers d’usuaris simultanis.
- Si fas streaming intensiu o transcodificació (FFmpeg).
- Si necessites xarxa molt ràpida (1–10 Gbps).
- Si tens requeriments empresarials estrictes.

Per a un projecte mitjà, **un VPS és suficient**.

---

## Conclusió

| Opció | Recomanada? | Motiu |
|-------|-------------|--------|
| **Hosting tradicional** | ❌ No | No apte per Node.js ni streaming. |
| **VPS** | ⭐ Sí | Ideal per a APIs i vídeo, amb bon preu i control total. |
| **Servidor dedicat** | ⚠️ Només projectes grans | Més rendiment però cost elevat. |

---

Si necessites, puc generar també una secció extra per explicar **com desplegar el backend Express** (amb PM2 + Nginx), o un **docker-compose**, o una guia completa d’instal·lació.
