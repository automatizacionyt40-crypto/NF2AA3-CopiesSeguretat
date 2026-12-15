# NF2AA3 – Còpies de seguretat

**Memòria de la pràctica: Windows 11 + VirtualBox + Duplicati**

Data de realització: 15/12/2026

> Versió en Word: [MEMORIA_PRACTICA_NF2AA3.docx](MEMORIA_PRACTICA_NF2AA3.docx) · Captures: [NF2AA3_EVIDENCIES/](NF2AA3_EVIDENCIES/)

## Índex

1. [Objectiu i requisits de la pràctica](#1-objectiu-i-requisits-de-la-pràctica)
2. [Entorn de treball](#2-entorn-de-treball)
3. [Afegir el segon disc a la màquina virtual](#3-afegir-el-segon-disc-a-la-màquina-virtual)
4. [Inicialitzar i formatar el disc (D: BACKUPS)](#4-inicialitzar-i-formatar-el-disc-d-backups)
5. [Descàrrega i instal·lació de Duplicati](#5-descàrrega-i-installació-de-duplicati)
6. [Fitxers de prova](#6-fitxers-de-prova)
7. [Tasca 1: còpia local cada hora](#7-tasca-1-còpia-local-cada-hora)
8. [Tasca 2: còpia a Google Drive cada dia a les 18:00](#8-tasca-2-còpia-a-google-drive-cada-dia-a-les-1800)
9. [Comprovació de les còpies](#9-comprovació-de-les-còpies)
10. [Prova de restauració](#10-prova-de-restauració)
11. [Incidències i solucions](#11-incidències-i-solucions)
12. [Llista de comprovació de requisits](#12-llista-de-comprovació-de-requisits)
13. [Conclusions](#13-conclusions)

---

## 1. Objectiu i requisits de la pràctica

L'objectiu és protegir les dades del perfil d'usuari d'una màquina virtual Windows 11 amb una estratègia de còpies de seguretat que combina un destí local i un destí al núvol. Segueix l'esquema 3-2-1: tres còpies de les dades, en dos suports diferents, i una d'elles fora de l'equip.

Requisits de l'enunciat i de la guia de Duplicati:

- Màquina virtual Windows 11 amb dos discos: el del sistema i un disc secundari de 10 GB.
- Disc secundari inicialitzat, formatat en NTFS, amb la lletra **D:** i l'etiqueta **BACKUPS**.
- Instal·lació de Duplicati des del web oficial, amb inici automàtic amb el sistema.
- Tasca 1: còpia del perfil d'usuari (`C:\Users`) al disc secundari, **cada hora**.
- Tasca 2: còpia del perfil d'usuari a **Google Drive** (compte personal, no de l'escola), **cada dia a les 18:00**.
- Xifratge AES-256, filtres per excloure els fitxers temporals i les memòries cau, i retenció intel·ligent.
- Fitxers de prova a les carpetes de l'usuari (sobretot a Documents), comprovació de les còpies i prova de restauració.

## 2. Entorn de treball

| Element | Valor |
|---|---|
| Amfitrió | Windows 11 Pro amb Oracle VirtualBox 7.2.10 |
| Màquina virtual | w11 – Windows 11 Enterprise Evaluation (64 bits), EFI, Secure Boot, TPM 2.0 |
| Recursos de la VM | 8 GB de RAM, 8 CPU, xarxa NAT, VBoxSVGA |
| Disc del sistema | w11.vdi – 80 GB (SATA, port 0) |
| Disc de còpies | w11_backups.vdi – 10 GB, dinàmic (SATA, port 2) |
| Programari de còpia | Duplicati 2.4.1.2 (interfície web a `http://127.0.0.1:8200`) |

## 3. Afegir el segon disc a la màquina virtual

Amb la VM apagada, es crea un disc VDI de 10 GB d'assignació dinàmica i es connecta al controlador SATA. Les ordres equivalents són:

```
VBoxManage createmedium disk --filename w11_backups.vdi --size 10240 --format VDI
VBoxManage storageattach w11 --storagectl SATA --port 2 --device 0 --type hdd --medium w11_backups.vdi
```

**Verificació:** VirtualBox mostra els dos discos, w11.vdi (80 GB) i w11_backups.vdi (10 GB).

![Segon disc de 10 GB a VirtualBox](NF2AA3_EVIDENCIES/01_virtualbox_disc.png)

## 4. Inicialitzar i formatar el disc (D: BACKUPS)

A l'Administració de discos (`diskmgmt.msc`) s'inicialitza el disc nou amb GPT. Després es crea un volum simple amb tot l'espai, es formata en **NTFS** i s'hi assigna la lletra **D:** i l'etiqueta **BACKUPS**.

**Verificació:** apareix el volum BACKUPS (D:) de 9,98 GB, NTFS i en bon estat.

![Volum BACKUPS (D:)](NF2AA3_EVIDENCIES/02_disc_backups.png)

## 5. Descàrrega i instal·lació de Duplicati

Duplicati es descarrega del web oficial (duplicati.com) amb l'instal·lador `.msi` per a Windows x64, rebutjant les galetes no necessàries. A la instal·lació s'accepta la llicència MIT i es deixa marcada l'opció **«Launch Duplicati at system startup»**. Així, les còpies programades s'executen encara que l'usuari no obri el programa.

![Descàrrega de Duplicati](NF2AA3_EVIDENCIES/03a_descarrega_duplicati.png)

![Opció d'inici automàtic](NF2AA3_EVIDENCIES/03b_instalacio_opcions.png)

![Instal·lació completada](NF2AA3_EVIDENCIES/03_instalacio_duplicati.png)

Després de reiniciar la VM, Duplicati s'inicia sol i obre la interfície web. Al primer accés es tria «Proceed without connecting to console».

![Interfície web de Duplicati](NF2AA3_EVIDENCIES/03c_interficie_duplicati.png)

## 6. Fitxers de prova

Es creen fitxers de prova a la carpeta Documents de l'usuari:

- `Documents\Proves_NF2AA3\document_1.txt` … `document_5.txt` (48 bytes cadascun)
- `Documents\Proves_NF2AA3\fitxer_gran_5MB.dat` (5.242.880 bytes, creat amb `fsutil`)
- `Desktop\nota_escriptori.txt`
- Més tard, `document_6_incremental.txt`, per comprovar que la còpia horària recull els canvis.

![Fitxers de prova](NF2AA3_EVIDENCIES/04b_fitxers_prova_documents.png)

## 7. Tasca 1: còpia local cada hora

### 7.1 General

- Nom: **«Còpia Local - C Users»**.
- Xifratge: **AES-256**, amb una contrasenya forta. La contrasenya no es mostra en aquesta memòria. Si es perd, la còpia no es pot recuperar.

### 7.2 Origen i filtres

L'origen és `C:\Users\`. Per no copiar dades inútils o que canvien constantment, s'afegeixen dos filtres de tipus «Excludes folders where name contains»: **Temp** i **Cache**.

![Origen i filtres](NF2AA3_EVIDENCIES/04_configuracio_origen.png)

### 7.3 Destí local

El destí és la carpeta local `D:\Backups\DuplicatiLocal`. La prova de connexió és correcta.

![Destí local](NF2AA3_EVIDENCIES/05_destinacio_local.png)

### 7.4 Programació

Programació personalitzada: primera execució el 15/12/2026 a les 17:30, que es repeteix **cada hora**, tots els dies.

![Programació horària](NF2AA3_EVIDENCIES/06_programacio_horaria.png)

### 7.5 Opcions

- Volums de 50 MB.
- Retenció **«Smart backup retention»**: es guarda una còpia per a cadascun dels últims 7 dies, de les últimes 4 setmanes i dels últims 12 mesos.

![Retenció intel·ligent](NF2AA3_EVIDENCIES/06b_opcions_retencio_local.png)

## 8. Tasca 2: còpia a Google Drive cada dia a les 18:00

### 8.1 General, origen i filtres

- Nom: **«Còpia Google Drive - C Users»**.
- Xifratge: **AES-256**, amb una contrasenya pròpia.
- Origen i filtres: els mateixos que a la tasca local (`C:\Users\`, excloent Temp i Cache).

### 8.2 Destí Google Drive

Es tria Google Drive com a destí, amb la carpeta remota `Duplicati_NF2AA3`. En prémer **AuthID** s'obre el gestor OAuth oficial de Duplicati. Allà s'inicia sessió personalment amb un **compte de Google personal** (no el de l'escola) i s'autoritza l'accés limitat. Després, l'AuthID es retorna a Duplicati.

![Gestor OAuth](NF2AA3_EVIDENCIES/07a_google_drive_oauth.png)

La primera prova indica «Folder does not exist», perquè la carpeta encara no existeix. En continuar, Duplicati la crea amb **«Create folder»**.

![Destí Google Drive](NF2AA3_EVIDENCIES/07_google_drive.png)

### 8.3 Programació i opcions

Programació personalitzada: primera execució el 15/12/2026 a les **18:00**, que es repeteix **cada dia**, tots els dies. La retenció és intel·ligent.

![Programació diària 18:00](NF2AA3_EVIDENCIES/08_programacio_diaria.png)

![Retenció de la còpia a Drive](NF2AA3_EVIDENCIES/08b_opcions_retencio_drive.png)

## 9. Comprovació de les còpies

### 9.1 Còpia local

Llançada manualment, la còpia acaba correctament: **1 versió**, amb 1,13 GB d'origen que ocupen **633,27 MB** al destí, gràcies a la compressió i la deduplicació.

![Còpia local en curs](NF2AA3_EVIDENCIES/09a_copia_local_en_curs.png)

![Còpia local completada](NF2AA3_EVIDENCIES/09_copia_correcta.png)

El registre mostra 72 avisos de fitxers bloquejats del sistema (vegeu les incidències) i 0 fitxers amb error.

![Avisos del registre](NF2AA3_EVIDENCIES/09b_avisos_fitxers_bloquejats.png)

Al disc D: hi ha **27 fitxers xifrats (`.aes`)**, entre els volums `dblock` i la llista `dlist`, amb un total de 633.274.767 bytes. Sense la contrasenya no es poden llegir.

![Fitxers xifrats a D:](NF2AA3_EVIDENCIES/05b_fitxers_xifrats_disc_D.png)

### 9.2 Còpia a Google Drive

Llançada manualment, puja ~675 MB a ~9 MB/s i acaba correctament: **1 versió**, amb 1,13 GB d'origen i **637,25 MB** al destí.

![Còpia a Drive en curs](NF2AA3_EVIDENCIES/09c_copia_drive_en_curs.png)

![Còpia a Drive completada](NF2AA3_EVIDENCIES/09d_copia_drive_correcta.png)

### 9.3 Execució programada i historial

Abans de les 17:30 es crea `document_6_incremental.txt` i no es llança cap còpia manualment. A les **17:30**, Duplicati executa la tasca local automàticament i crea una **segona versió**.

![Execució programada](NF2AA3_EVIDENCIES/11_execucio_programada.png)

![Historial de versions](NF2AA3_EVIDENCIES/11b_historial_versions.png)

El fitxer nou apareix a la versió de les 17:30:

![Fitxer incremental a la còpia](NF2AA3_EVIDENCIES/11c_fitxer_incremental_a_copia.png)

## 10. Prova de restauració

Es fa des de la tasca local: Restore → versió de les 17:05 → cerca «Proves_NF2AA3» → se seleccionen els 6 fitxers. Per no sobreescriure dades personals, es restaura a una **ubicació alternativa** (`C:\Restauracio_NF2AA3\`) amb l'opció «Save different versions with timestamp».

![Opcions de restauració](NF2AA3_EVIDENCIES/10a_opcions_restauracio.png)

Restauració completada: 6 fitxers (5 MiB).

![Restauració completada](NF2AA3_EVIDENCIES/10_restauracio.png)

Per comprovar la integritat es compara l'**MD5** dels originals i dels restaurats amb `Get-FileHash`. Els 6 hashes són idèntics.

![Verificació amb hash](NF2AA3_EVIDENCIES/10b_verificacio_hash_restauracio.png)

## 11. Incidències i solucions

| Incidència | Causa | Solució |
|---|---|---|
| La lletra D: estava ocupada | La unitat de CD/DVD de la VM tenia la lletra D: | Es canvia el CD-ROM a R: i es crea el volum amb D: |
| Etiqueta barrejada («Nuevo volBACKUPS») | El camp tenia text per defecte | S'esborra el contingut del camp i es torna a escriure |
| D: apareix «Cifrado con BitLocker» | Xifratge automàtic de dispositiu de Windows 11 | No afecta la pràctica. Queda documentat i es pot desactivar si cal |
| Duplicati no s'obria («lock file was locked») | Ja hi havia una instància en segon pla | Es reinicia la VM. Duplicati s'inicia sol, i això també comprova l'inici automàtic |
| «Include everything» no afegia l'origen | Comportament de la interfície | Es fa clic a la carpeta Users de l'arbre |
| 72 avisos «FileLocked» | Fitxers de `AppData\Local\Packages\MicrosoftWindows.Client.CBS_…` en ús | 0 errors. Millora possible: executar Duplicati com a servei amb VSS (`snapshot-policy`) |
| «Folder does not exist» a Drive | La carpeta encara no existia | Duplicati la crea amb «Create folder» |
| El navegador oferia desar contrasenyes | Gestor de contrasenyes d'Edge | Es rebutja per no desar secrets al navegador |

## 12. Llista de comprovació de requisits

| Requisit | Estat | Evidència |
|---|---|---|
| VM Windows 11 revisada | ✅ Fet | 01 |
| Segon disc de 10 GB a VirtualBox | ✅ Fet | 01 |
| Disc inicialitzat i formatat NTFS | ✅ Fet | 02 |
| Lletra D: i etiqueta BACKUPS | ✅ Fet | 02 |
| Duplicati descarregat del web oficial i instal·lat | ✅ Fet | 03a, 03b, 03 |
| Interfície operativa i inici automàtic | ✅ Fet | 03c |
| Origen C:\Users amb filtres | ✅ Fet | 04 |
| Fitxers de prova a Documents | ✅ Fet | 04b |
| Destí 1: disc local D: | ✅ Fet | 05, 05b |
| Programació cada hora | ✅ Fet | 06 |
| Execució automàtica horària comprovada | ✅ Fet | 11, 11b, 11c |
| Destí 2: Google Drive (compte personal) | ✅ Fet | 07a, 07 |
| Programació diària a les 18:00 | ✅ Fet | 08 |
| Xifratge AES-256 i retenció intel·ligent | ✅ Fet | 06b, 08b |
| Còpia local correcta | ✅ Fet | 09a, 09 |
| Còpia a Google Drive correcta | ✅ Fet | 09c, 09d |
| Historial de còpies | ✅ Fet | 09b, 11b |
| Restauració provada i verificada | ✅ Fet | 10a, 10, 10b |
| Execució automàtica a les 18:00 a Google Drive | ⏳ Pendent de comprovar | — |

## 13. Conclusions

La pràctica aplica l'esquema **3-2-1**: les dades originals són a C:, hi ha una còpia en un segon disc (D:) i una altra fora de l'equip, a Google Drive. Les dues còpies estan xifrades amb AES-256.

La còpia horària local permet recuperar ràpidament els canvis recents. La còpia diària al núvol protegeix davant de la pèrdua física de l'equip o d'un ransomware. La restauració, verificada amb hashes, demostra que les còpies són útils de veritat.

Les contrasenyes de xifratge s'han de guardar en un lloc segur, fora de l'equip, perquè sense elles les còpies no es poden recuperar.
