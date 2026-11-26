# Auditoria de Força Bruta com Kali Linux e Medusa

> **Aviso de uso ético:** Este repositório tem finalidade exclusivamente educacional no âmbito do bootcamp de Cibersegurança da DIO. Todos os conceitos, wordlists e exemplos destinam-se apenas a ambientes controlados e isolados (rede *Host-Only* com Kali Linux e Metasploitable 2).

## Objetivo do Projeto
Documentar e compreender o funcionamento de ataques de força bruta e *password spraying* em serviços comuns de rede (FTP, formulários Web e SMB), bem como estruturar medidas eficazes de prevenção, deteção e mitigação.

## Estrutura do Repositório
- `wordlists/users.txt` — Lista reduzida de utilizadores de teste para laboratório.
- `wordlists/passwords.txt` — Lista reduzida de palavras-passe fracas para validação controlada.
- `docs/comandos-medusa.md` — Referência de comandos com `nmap` e `medusa` para enumeração e auditoria nos cenários FTP, DVWA (Web) e SMB.

## Cenários Abordados
1. **Enumeração Inicial (`Nmap`):** Identificação de portas abertas e versões de serviços (`21/FTP`, `80/HTTP`, `445/SMB`).
2. **Força Bruta em FTP (`-M ftp`):** Validação de credenciais fracas em serviço de transferência de ficheiros sem limitação de tentativas.
3. **Automação em Formulário Web / DVWA (`-M http-form`):** Envio automatizado de requisições POST analisando mensagens de falha (`DENY-STRING`).
4. **Password Spraying em SMB (`-M smbnt`):** Teste de uma palavra-passe comum contra vários utilizadores para evitar bloqueio imediato de conta.

## Medidas de Prevenção e Mitigação
- **Bloqueio e Limitação de Tentativas (*Rate Limiting* / Fail2Ban):** Bloquear IPs após falhas consecutivas de autenticação em FTP, SSH e aplicações Web.
- **Política de Palavras-Passe Fortes e MFA:** Exigir complexidade mínima, proibir palavras-passe comuns e ativar autenticação multifator sempre que possível.
- **Proteção de Formulários Web:** Implementar CAPTCHA, tokens anti-CSRF e atraso progressivo (*throttling*) após falhas de login.
- **Endurecimento de Rede e SMB:** Desativar protocolos legados (FTP sem encriptação, SMBv1), restringir portas administrativas por firewall e monitorizar logs de falha de autenticação no SIEM.