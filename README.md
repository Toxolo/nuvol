# nuvol

1. Hosting web tradicional
🟦 Quin tipus d’hosting ofereixen i si són compatibles amb Node.js?

La majoria de hostings web tradicionals (com els que ofereixen moltes empreses barates) estan pensats per a:

PHP

MySQL

WordPress

Pujada d’arxius via FTP

Per tant:

La majoria NO són compatibles amb aplicacions Node.js.

Alguns ofereixen Node.js add-ons, però solen ser molt limitats i no estan pensats per a APIs amb streaming de vídeo.

🟦 Limitacions habituals

Els hostings compartits solen tindre:

Recursos limitats (CPU, RAM).

No permeten processos persistents (tu servidor Express ha de morir quan s’acaba la petició).

No pots instal·lar dependències del sistema (FFmpeg, Node 18, MongoDB…).

No tens control del servidor (no pots obrir ports, configurar firewall, etc.).

Velocitat de disc baixa → afecta al streaming de vídeo.

🟦 En quins casos seria una mala idea usar-los per a un backend de vídeo?

Seria una mala idea quan:

El backend ha de servir fitxers de vídeo grans, perquè aquests hostings:

Tenen limitacions de grandària d’arxius.

Tenen velocitat de transferència baixa.

Poden limitar peticions llargues (timeouts).

Necessites Node.js corrent 24/7 amb control total del procés.

Necessites streaming adaptatiu, range requests o processament de video.

Conclusió: Un hosting tradicional NO és apropiat per a un backend Express que serveix vídeo a altres dispositius.

2. VPS (Servidor Virtual Privat)
🟦 Què és un VPS?

Un VPS és un servidor virtual creat dins d’un servidor físic més gran.
T’ofereix:

Sistema operatiu complet (normalment Linux).

Accés root.

Possibilitat d’instal·lar el que vulgues (Node.js, Docker, Nginx…).

És com tindre un mini-servidor personal en Internet.

🟦 Proveïdors coneguts

Els més populars són:

Hetzner

OVHcloud

Ionos

Linode

DigitalOcean

Altres: Vultr, Scaleway, AWS Lightsail.

🟦 Responsabilitats si tries un VPS

Tu ho controles tot. Això vol dir també que tu ho configures i mantens tot:

✔ Seguretat del servidor

Configurar firewall (UFW).

Actualitzar el sistema.

Bloquejar login per SSH amb contrasenya.

Instal·lar certificats HTTPS (amb Let’s Encrypt).

✔ Administració del backend

Instal·lar Node.js, Nginx, etc.

Configurar processos amb PM2, Docker, Systemd.

Gestionar logs, reinicis, còpies de seguretat.

✔ Manteniment

Aplicar actualitzacions de seguretat.

Monitoritzar l’ús de CPU, disc i memòria.

Escalar el servidor si fa falta.

Avantatge: Preu molt assequible i control total.
Inconvenient: Requereix més coneixements tècnics.

3. Servidors dedicats
🟦 Diferència entre VPS i servidor dedicat
Aspecte	VPS	Servidor dedicat
Hardware	Compartit (virtual)	Exclusiu (físic només per a tu)
Preu	Baix-mitjà	Alt
Rendiment	Bo, però limitat	Molt alt i constant
Control	Alt	Total
Escalabilitat	Mitjana	Baixa (cal canviar de servidor físic)

En un servidor dedicat:

Tens tot el hardware per a tu (CPU, RAM, disc).

Perfecte per a càrregues molt altes o streaming intensiu.

🟦 Quan seria necessari un servidor propi?

Pot ser necessari si:

Tens milers d’usuaris reproduint vídeo simultàniament.

El projecte implica transcodificació de vídeo (per exemple amb FFmpeg).

Necessites discos molt ràpids, 10Gbps de xarxa, o CPU potent.

Voleu controlar absolutament tot el stack.

Gestioneu una aplicació d’empresa amb requeriments estrictes.

Per a un projecte “normal” amb un backend Express que serveix vídeos a un nombre limitat d’usuaris, un VPS és més que suficient.

🏁 Conclusió general
Opció	Recomanada?	Per què
Hosting web tradicional	❌ No	No apte per Node.js ni streaming.
VPS	⭐ Millor opció	Bon preu, control complet, ideal per APIs i vídeo.
Servidor dedicat	⚠️ Només per grans projectes	Car i potent, només necessari si hi ha molta càrrega.
