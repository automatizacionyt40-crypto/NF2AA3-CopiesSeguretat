# NF2AA3 – Còpies de seguretat (Windows 11 + Duplicati)

Lliurament de la pràctica NF2AA3.

- `MEMORIA_PRACTICA_NF2AA3.docx`: memòria amb els passos, explicacions, incidències, solucions i checklist de requisits.
- `NF2AA3_EVIDENCIES/`: captures de pantalla de cada fase (01–11c).

## Resum
- VM Windows 11 a VirtualBox amb un segon disc de 10 GB: `BACKUPS (D:)`, NTFS.
- Duplicati 2.4.1.2, amb inici automàtic.
- Tasca 1: `C:\Users` → `D:\Backups\DuplicatiLocal`, cada hora, AES-256, retenció intel·ligent.
- Tasca 2: `C:\Users` → Google Drive (`Duplicati_NF2AA3`), cada dia a les 18:00, AES-256, retenció intel·ligent.
- Restauració provada a una ubicació alternativa i verificada amb hash MD5.
