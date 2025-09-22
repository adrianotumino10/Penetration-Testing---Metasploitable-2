# 📊 Metodologia di Scansione

## Scansione Completa Porte
**File**: `scansione_completa.txt`  
**Comando**: `nmap -e eth1 -p- -T4 -sS -sV -O --version-all -oA initial <<ip target>>

### Obiettivi:
- Identificare TUTTE le porte TCP aperte
- Rilevare versioni esatte dei servizi
- Fingerprinting del sistema operativo
- Creare mappa completa del target

### Risultati Chiave:
- 25+ porte aperte identificate
- 4 servizi con backdoor critiche
- Sistema: Linux 2.6.9-2.6.33 (obsoleto)
- Multiple versioni software vulnerabili

## Scansione Approfondita SMB
**File**: `Scansione_servizi_SMB.txt`
**Comando**: `nmap -p 139,445 --script=smb-enum-shares,smb-enum-users,smb-os-discovery <<ip target>>

### Obiettivi:
- Enumerare utenti SMB senza autenticazione
- Identificare share con accesso anonimo
- Verificare versione e configurazione Samba

### Risultati Chiave:
- 38 utenti enumerati senza autenticazione
- 2 share con accesso anonimo READ/WRITE
- Samba 3.0.20-Debian (2005) - obsoleto