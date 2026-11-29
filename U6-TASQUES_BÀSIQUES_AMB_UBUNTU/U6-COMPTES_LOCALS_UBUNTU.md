---
title: U6. GESTIÓ D'USUARIS I GRUPS
author: "@tofermos 2024"
lang: "ca-ES"
papersize: A4
linestretch: 1.5
output:
  pdf_document:
    toc: true
    keep_tex: true
    latex_engine: xelatex
  html_document:
    toc: true
    toc_float: true
    toc_depth: 3
    df_print: paged
    number_sections: false
---

\newpage
\renewcommand\tablename{Tabla}

# 1 Resum 

En esta unitat aprendrem com crear, modificar i eliminar comptes locals (usuaris i grups) de Linux des de l'entorn gràfic i des de terminal. Haurem de ser capaços de dominar:

# 2 Consideracions prèvies

* Comptes = usuaris +  grups.
* El permís es dona a comptes sobre carpetes o fitxers.
* Un usuari pot pertanyer a més d'un grup.
* Si un usuari pertany a més d'un grup té els permisos i drets que tenen tots els grups.
* Un usuari pot fer canvis sobre la seua configuració, però no pot canviar-se de grup.
* Hi ha un superusuari (root) normalment inhabilitat.
* Hi ha un grup (sudo) que els usuaris que pertanyen a ell poden actuar com a root (afegint *sudo* en les ordres)


# 3 PROPIETARI I GRUP PROPIETARI

El fitxers i carpetes tenen assignat un usuari porpietari (U) ni un grup propietari (G) que podrem canviar si som el propietari o podem emular el root (som sudoer).

En el CLI podem veure esta metainfomació amb 'ls -l' o 'stat'

## 3.1 Des del CLI.

### 3.1.1 Amb 'ls -l CARPETA' veiem els propietaris del cada element (fitxer o subcarpeta) de la carpeta:
```
tomas@portatil:~/Documents$ ls -l SOFTWARE/
total 410140
-rw-rw-r--  1 tomas tomas 275183064 d’oct.    9  2023  AcroRdrDC2300620320_ca_ES.exe
-rw-rw-r--  1 tomas tomas  51131568 d’abr.   11  2019  AutoFirma_1_6_5.deb
drwxrwxr-x  4 tomas tomas      4096 de nov.   6 23:18  EINES
drwxrwxr-x  2 tomas tomas      4096 de nov.   9 12:22  ISOs
drwxr-xr-x 21 tomas tomas      4096 de març  10  2023 'Office 2010'
```
### 3.1.2 Amb 'ls -ld CARPETA' veiem els propietaris de la carpeta en si:
```
tomas@portatil:~/Documents$ ls -ld SOFTWARE/
drwxrwxr-x 5 tomas tomas 4096 de nov.  10 17:23 SOFTWARE/
```
### 3.1.3 Si indiquem nom de fitxer, també ens dona la informació
```
tomas@portatil:~/Documents$ ls -l SOFTWARE/A*
-rw-rw-r-- 1 tomas tomas 275183064 d’oct.    9  2023 SOFTWARE/AcroRdrDC2300620320_ca_ES.exe
-rw-rw-r-- 1 tomas tomas  51131568 d’abr.   11  2019 SOFTWARE/AutoFirma_1_6_5.deb
```

L'ordre stat només he indiquem el nom dels fitxers o carpetes que volem consultar
```
tomas@portatil:~/Documents/SOFTWARE$ ls
 AcroRdrDC2300620320_ca_ES.exe   AutoFirma_1_6_5.deb   EINES   ISOs  OperaGXSetup.exe
tomas@portatil:~/Documents/SOFTWARE$ stat OperaGXSetup.exe 
  Fitxer: OperaGXSetup.exe
       Mida: 6611664   	Blocs: 12920      Bloc d’E/S: 4096   fitxer ordinari
Dispositiu: 10302h/66306d	Node‐i: 419422      Enllaços: 1
Accés: (0664/-rw-rw-r--)  UID: ( 1000/   tomas)   GID: ( 1000/   tomas)
Accés: 2026-11-14 18:44:43.842403524 +0100
Modificació: 2024-06-27 00:46:23.192599000 +0200
      Canvi: 2024-06-27 01:40:15.780344021 +0200
  Naixement: 2024-06-27 00:56:18.721896203 +0200
tomas@portatil:~/Documents/SOFTWARE$ stat EINES/
  Fitxer: EINES/
       Mida: 4096      	Blocs: 8          Bloc d’E/S: 4096   directori
Dispositiu: 10302h/66306d	Node‐i: 2506759     Enllaços: 4
Accés: (0775/drwxrwxr-x)  UID: ( 1000/   tomas)   GID: ( 1000/   tomas)
Accés: 2026-11-28 12:39:55.659145007 +0100
Modificació: 2026-11-06 23:18:46.075829729 +0100
      Canvi: 2026-11-06 23:18:46.075829729 +0100
  Naixement: 2023-09-19 22:33:13.757802004 +0200
```

# 4. USUARIS i GRUPS

## 4.1 Des del CLI.

### 4.1.1 Alta d'usuari: *useradd*

Creem un usuari "vicenta" assignant-li com a grup principal "tomas" ( paràmetre "-g" ).

* -g grup principal
* -G l'afegim a un segon grup
* -s li assignem un shell per defecte
* -c Un descriptor
* -h Directori de treball (home)...
* -m ...el crea  (make) si no existeix


La contrassenya s'assigna amb "passwd"

```bash
tomas@tomas-VirtualBox:~$ sudo useradd vicenta -g grContabilidad -m -d /home/vta -s /bin/bash -c "Vicenta Ferrer"
tomas@tomas-VirtualBox:~$ sudo useradd vicenta -aG grFacturacion
tomas@tomas-VirtualBox:~$ sudo passwd vicenta
Nova contrasenya de : 
Torneu a escriure la nova contrasenya de : 
passwd: s'ha actualitzat la contrasenya satisfactòriament
tomas@tomas-VirtualBox:~$ 
```
Comprovem els grups...

```bash
tomas@tomas-VirtualBox:~$ cat /etc/group|grep Contab
grContabiliad:x:1002:vicenta
tomas@tomas-VirtualBox:~$ groups vicenta
vicenta : grContabilidad grFacturacion
```

### 4.1.2 Modificació d'usuari: *usermod*

Com exemple, afegim l'usuari al grup "rosa". Compte!, hem d'incloure els grups secundaris existents si no afegim "-a"

```bash
tomas@tomas-VirtualBox:~$ sudo usermod vicenta -G rosa,pere
```
Compte! Amb -G hem d'indicar la llista sencera de grups

Observem al fitxer de grups en quants està vicente
```bash
tomas@tomas-VirtualBox:~$ cat /etc/group|grep vicenta
grContabilitat:x:1001:vicenta
grFacturacion:x:1002:vicenta
```
També amb l'ordre *groups*

```bash
tomas@tomas-VirtualBox:~$ groups vicenta
vicenta : tomas grContabilidad grFacturacion
```

O amb id
```bash
tomas@tomas-VirtualBox:~$ id vicenta
uid=1001(vicenta) gid=1001(grContabilidad) grups=1002(grFacturacion)
```

Amb els paràmetres "-G" i "-aG" (add)

```bash
tomas@tomas-VirtualBox:~$ sudo usermod vicenta -aG grVendedores
```
```bash
tomas@tomas-VirtualBox:~$ id vicenta
uid=1001(vicenta) gid=1001(grContabilidad) grups=1002(grFacturacion),27(sudo)
```
### 4.1.3 Eliminació: *userdel*

Sobre el *userdel* convé conéixer el paràmtre "-r" per borrar els directoris de treball i saber que si el grup principal conté altres usuaris es manté.

```bash
tomas@tomas-VirtualBox:~$ sudo userdel -r pere
userdel: no s'eliminarà el grup pere donat que hi ha usuaris assignats.
userdel: pere no s'ha trobat la cua de correu (/var/mail/pere)
```
### 4.1.4 Alta de grups: *groupadd*

Ja hem vist com assignar usuaris a grups amb "usermod" veiem ara ordres de grups.
```bash
tomas@tomas-VirtualBox:~$ sudo groupadd gr1
[sudo] contrasenya per a tomas: 
tomas@tomas-VirtualBox:~$ sudo groupadd -r gr2
```
### 4.1.5 Eliminació de grups: *groupdel*

```bash
tomas@tomas-VirtualBox:~$ sudo useradd  -g gr1 joana
tomas@tomas-VirtualBox:~$ sudo groupdel gr1
groupdel: no es pot eliminar el grup primari de l'usuari «joana»
```

### 4.1.6 Administració dels grups

Afegir un usuari a un grup. Veiem les dos alternatives:

* amb el gpasswd -a

* amb el usermod -a -G

Per a eliminar un usuari del grup. Veiem les dos alternatives:

* amb el gpasswd -d

* amb el usermod -G  ( indicant els grups excepte el que volem llevar )

(l'opció -G té el perill d'oblidar-nos-en d'algun grup!)

Al següent exemple afegim enric a gr2, l'eliminem i el tornem a afegir.

```bash
tomas@tomas-VirtualBox:~$ sudo gpasswd -a enric gr2
S'està afegint l'usuari enric al grup gr2
tomas@tomas-VirtualBox:~$ sudo gpasswd -d enric gr2
S'està eliminant l'usuari enric del grup gr2
tomas@tomas-VirtualBox:~$ sudo usermod enric -a -G gr2
```
*(NO solen usar-se contrassenyes de grup. No estudiar)*
Afegir i eliminar contrasenya al grup 
```bash
sudo gpasswd gr1
```
```bash
sudo gpasswd -r gr1
```
El fitxer de contrassenyes encriptades de grup...
```bahs
sudo cat/etc/gshadow
...
...
gr1:::
gr2:!::enric
```

## 4.2 Canvi d'usuari (su/exit)

En l'emulador de terminal (o terminal en Debian sense GUI) podem canviar d'usuari **su**

![su usuari](png/su.png)

Per tornar a la sessió anterior hem de fer **exit**

### 4.2.1 Relació entre els processos dels dos usuaris

```
Sessió de tomas
│
└── bash (tomas)
    │
    └── su rosa
        │
        └── bash (rosa)
            │
            ├── ls
            ├── nano
            └── altres processos
```
### 4.2.2 Què comparteixen

| Element | Comportament |
|---|---|
| Terminal | Comparteixen el mateix terminal. |
| Shell | Cadascun té la seua shell. |
| UID | Cadascun té el seu identificador d'usuari. |
| Permisos | S'apliquen els de l'usuari actiu. |
| Directori actual | Inicialment es manté el de tomas. |
| Directori personal (`HOME`) | Passa a ser el de rosa. |
| Processos | Hi ha una relació jeràrquica pare-fill. |
| Sessió original | Continua existint mentre treballem com a rosa. |

## 4.3 Gestió des del GUI

Observem que els UID son els identificador únics d'usuari (com un NIA, DNI, NUSS o adreça MAC): 

* Els usuaris que inicien sessió (persones) comença per 1000 per defecte.
* Els usuaris que corresponen a software de sistema (servicis), tenen valors distints. root és 0.

Si no indiquem grup, en crea un amb el mateix nom que l'usuari assigna un GID (major que 1000 també).

![Figura1:Usuario. Login](png/usuarisGUI1.png)


![Figura2:Usuario. Grups](png/usuarisGUI2.png)


![Figura3:Usuario. Directori de treball i shell](png/usuarisGUI3.png)


# 5 PERFIL d'USUARI

Es el directori de treball de cada usuari, on es creen les seues carpetes personals. El SO els assigna permís d'escriptura només al propietari, de forma que només ell o un sudoer poden crear, eliminar o modificar el contingut.

```
tomas@portatil:~$ ls -ld /
drwxr-xr-x 24 root root 4096 de nov.  28 12:44 /
tomas@portatil:~$ ls -ld /home/
drwxr-xr-x 9 root root 4096 de nov.  28 23:52 /home/
tomas@portatil:~$ ls -ld /home/tomas
drwxr-xr-x 71 tomas tomas 12288 de nov.  28 23:52 /home/tomas
tomas@portatil:~$ ls -l /home/tomas
drwxr-xr-x   4 tomas tomas         204800 de nov.  26 16:55 Baixades
drwxr-xr-x  13 tomas tomas          20480 de nov.  14 18:14 Documents
drwxr-xr-x   2 tomas tomas           4096 de nov.  11 09:36 Escriptori
drwxr-xr-x   5 tomas tomas          20480 de nov.  25 23:14 Imatges
drwxr-xr-x   3 tomas tomas           4096 de set.  12  2025 Plantilles
drwxr-xr-x   2 tomas tomas           4096 de jul.  23  2021 Públic
drwxr-xr-x   4 tomas tomas           4096 de maig  26  2026 Vídeos
drwxrwxr-x   7 tomas tomas           4096 de nov.   9 23:30 VirtualBox VMs
```

![Perfil d'usuari](png/perfil.png)

Comprovem que existeix el directori *home* però no conté els directoris del perfil "Documents", "Baixades"... Cal iniciar la sessió des de l'entorn gràfic.

```bash
tomas@tomas-VirtualBox:~$ ls /home/vta
tomas@tomas-VirtualBox:~$ ls /home
enric  pere  rosa  tomas  vta
tomas@tomas-VirtualBox:~$ 
```
Amb el primer inici de sessió en el PC de l'usuari nou, es crea el perfil sencer ( carpetes Documents, Baixades...)

>PROPIETARI 
>És molt important que es fixeu en el propietari del directori, fent *ls -l* o també amb *stat* abans de canviar permisos
>Si creem l'usuari amb useadd i no indiquem el directori de treball amb -md, no podrem inciar sessió en el GUI



# 6 Detalls 


## 6.1 Fitxers de configuració dels comptes locals. 

En el present curs (SOM) ens centrarem en els dos primers.

| **Fitxer**                 | **Funció**                                                                 | **Exemple de Contingut**                                 |
|----------------------|---------------------------------------------------------------------|---------------------------------------------------|
| **/etc/passwd**      | Informació bàsica dels usuaris (UID, directori inicial, shell).   | `user:x:1001:1001:/home/user:/bin/bash`            |
| **/etc/group**      | Informació dels grups (GID, membres).                             | `group:x:1001:user1,user2`                          |
| /etc/shadow      | Contrasenyes encriptades i configuració de caducitat.             | `user:$6$...:19000:0:99999:7:::`                    |
| /etc/gshadow           | Configuració avançada de grups (inclou contrasenyes de grup).             | `group:!:1001:user1,user2`            |
| /etc/login.defs        | Paràmetres globals per usuaris (expiració de contrasenyes, UID/GID).      | `PASS_MAX_DAYS 90`                    |
| /etc/default/useradd   | Configuració predeterminada per nous usuaris.                             | `SHELL=/bin/bash`                    |
|/etc/skel/             | Plantilla per als nous usuaris (fitxers inicials).                        | `.bashrc`, `.profile`                   |
|/etc/security/limits.conf | Límits de recursos per als usuaris.                                       | `user hard nofile 1024`              |
|/etc/security/pwquality.conf| Complexitat de la contrassenya||
|/etc/pam.d/common-password|Fitxer associat a la configuració de contrassenyes||

## 6.2 Identificadors únics: UID i GID

En sistemes Ubuntu, els **UID** (User ID) i **GID** (Group ID) es divideixen en intervals segons els tipus de comptes.

| **Tipus de Compte**      | **Interval UID/GID**  | **Descripció**                                                                 |
|---------------------------|-----------------------|-------------------------------------------------------------------------------|
| **Usuaris del sistema**   | 0–999                | Comptes reservats per al sistema i serveis. Inclou l'usuari `root` (UID 0).    |
| **Usuaris normals**       | 1000–59999           | Comptes creats per usuaris humans (per defecte, comença a 1000).               |
| **UID dinàmics**          | 60000–65533          | Reservat per a comptes temporals o dinàmics (normalment creats per processos). |


