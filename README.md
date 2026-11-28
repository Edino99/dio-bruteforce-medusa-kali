# Laboratório de auditoria de autenticação com Kali Linux e Medusa

Projeto educacional para estudar tentativas de autenticação em serviços de laboratório, observar os registros gerados e relacionar os resultados a medidas de defesa. O alvo previsto é uma VM Metasploitable 2; o cenário Web usa o DVWA, caso esteja disponível na instalação do laboratório.

> **Escopo:** execute os comandos somente contra a VM vulnerável que você controla, na rede Host-Only do laboratório. Não use endereços públicos, redes da empresa/escola ou sistemas de terceiros. As wordlists do repositório são pequenas e feitas para esta demonstração.

## O que o projeto cobre

- Descoberta limitada dos serviços FTP, HTTP e SMB no alvo do laboratório.
- Teste controlado de uma lista pequena de credenciais no FTP.
- Demonstração do módulo `web-form` do Medusa com o DVWA, se a versão e o formulário instalados forem compatíveis.
- Enumeração SMB e password spraying com uma senha de laboratório contra uma lista curta de usuários.
- Validação manual e registro dos resultados, com recomendações de mitigação.

Este repositório contém também o projeto acadêmico anterior em [`PROJETO-MALWARE/`](./PROJETO-MALWARE/). Ele é independente deste laboratório de Medusa.

## Estrutura

```text
.
├── README.md
├── docs/
│   ├── comandos-medusa.md       # Preparação, comandos e validação
│   └── relatorio-laboratorio.md # Modelo para registrar a sua execução
├── wordlists/
│   ├── users.txt                # Usuários fictícios/de laboratório
│   └── passwords.txt            # Senhas fracas de teste
└── PROJETO-MALWARE/             # Projeto acadêmico independente
```

## Pré-requisitos

- VirtualBox instalado no computador.
- VM Kali Linux para executar as ferramentas.
- VM Metasploitable 2 para servir como alvo intencionalmente vulnerável.
- Medusa, Nmap e `enum4linux` disponíveis na VM Kali.

Consulte a [documentação oficial do Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/) para obter e iniciar a VM vulnerável. No VirtualBox, configure as placas de rede das duas VMs em **Host-Only Adapter**, na mesma rede. Mantenha apenas essa interface ativa durante os testes e não use modo Bridge. O modo Host-Only permite comunicação com o host e entre VMs, sem conectar a VM à rede externa; confira a configuração no [manual do VirtualBox](https://www.virtualbox.org/manual/ch06.html#network_hostonly).

No Kali, atualize/instale ferramentas antes de iniciar a etapa isolada, se necessário:

```bash
sudo apt update
sudo apt install medusa nmap enum4linux smbclient
```

Confirme a interface e o endereço da VM alvo no console do Metasploitable 2 com `ifconfig` ou `ip addr`. Use esse IP real nos comandos; `192.168.56.101` abaixo é apenas um exemplo e pode não corresponder à sua rede.

## Roteiro

1. Monte e confira a rede Host-Only.
2. Identifique o IP da VM Metasploitable 2 e os serviços necessários.
3. Leia as opções dos módulos instalados do Medusa antes dos testes.
4. Execute os cenários limitados descritos em [`docs/comandos-medusa.md`](./docs/comandos-medusa.md).
5. Faça a validação manual e preencha [`docs/relatorio-laboratorio.md`](./docs/relatorio-laboratorio.md) com seus resultados reais e evidências.

Os comandos são exemplos para um único host, listas curtas e baixa concorrência. O guia não registra uma execução como concluída: preencha o relatório somente depois de realizar os testes na sua própria VM. O módulo web pode não funcionar com todas as versões/configurações do DVWA, especialmente quando o formulário usa tokens ou redirecionamentos.

## Recomendações de defesa

- Use senhas longas, exclusivas e MFA quando disponível.
- Aplique limitação de tentativas, atraso progressivo e bloqueio temporário com cuidado para evitar negação de serviço por bloqueio indevido.
- Restrinja FTP/SMB por firewall e desative serviços/protocolos sem necessidade; prefira SFTP/SSH a FTP sem criptografia.
- Monitore falhas repetidas, tentativas distribuídas e acessos de contas que não deveriam usar o serviço.
- Mantenha sistemas e aplicações atualizados e ensaie a resposta a incidentes.

## Referências

- [Medusa no Kali Linux — opções e instalação](https://www.kali.org/tools/medusa/)
- [Código oficial do módulo `web-form` do Medusa — opções FORM, DENY-SIGNAL e FORM-DATA](https://github.com/jmk-foofus/medusa/blob/master/src/modsrc/web-form.c)
- [Metasploitable 2 — documentação da Rapid7](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [VirtualBox — Host-Only Networking](https://www.virtualbox.org/manual/ch06.html#network_hostonly)
