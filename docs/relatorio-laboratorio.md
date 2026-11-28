# Relatório de execução — auditoria de autenticação

> Preencha este documento com observações da sua própria execução. Não marque cenários como concluídos sem executá-los na rede Host-Only e validar os resultados.

## Identificação

- **Autor:** [preencher]
- **Data e horário:** [preencher]
- **Host/hipervisor:** [preencher]
- **Kali Linux:** [versão]
- **Medusa:** [versão obtida com `medusa -V`]
- **Alvo:** Metasploitable 2 / DVWA
- **Endereço privado do alvo:** [preencher]
- **Rede:** VirtualBox Host-Only; [nome da rede e faixa]

## Escopo e preparação

- [ ] Duas VMs preparadas e na mesma rede Host-Only.
- [ ] Interface em modo Bridge desativada durante os testes.
- [ ] Endereço do alvo confirmado no console da VM vulnerável.
- [ ] Escopo confirmado: somente a VM própria Metasploitable 2.
- **Observações:** [preencher]

## Enumeração de serviços

- **Comando executado:** `nmap -n -sV -p 21,80,139,445 <IP-DO-ALVO>`
- **Data/hora:** [preencher]
- **Resultado observado:** [portas/serviços que realmente apareceram]
- **Arquivo de evidência:** [caminho ou nome]
- **Observações:** [preencher]

## Cenário FTP

- [ ] Teste executado com as listas curtas deste repositório.
- **Comando:** [colar o comando, omitindo segredos reais]
- **Resultado do Medusa:** [transcrever ou resumir a saída real]
- **Validação manual:** [sucesso/falha/não realizada; explicar]
- **Arquivo de evidência:** [preencher]
- **Interpretação:** [o que a política de autenticação permitiu observar]

## Cenário Web / DVWA

- [ ] Página e campos do formulário conferidos no navegador.
- [ ] Módulo `web-form` confirmado com `medusa -M web-form -q`.
- [ ] Teste executado / [ ] Não executado — incompatibilidade ou limitação: [descrever]
- **Caminho do formulário:** [preencher]
- **Texto de falha observado:** [preencher]
- **Resultado do Medusa:** [transcrever ou resumir a saída real]
- **Validação manual:** [sucesso/falha/não realizada; explicar]
- **Arquivo de evidência:** [preencher]
- **Limitações:** [ex.: CSRF, cookies, redirecionamentos, nível de segurança]

## Cenário SMB

- [ ] Enumeração SMB tentada com `enum4linux -U <IP-DO-ALVO>`.
- **Contas de laboratório observadas:** [preencher; não incluir contas pessoais]
- [ ] Password spraying testado com uma senha fictícia de laboratório e uma tentativa por usuário.
- **Resultado do Medusa:** [transcrever ou resumir a saída real]
- **Validação manual com `smbclient`:** [sucesso/falha/não realizada; explicar]
- **Arquivo de evidência:** [preencher]
- **Limitações:** [ex.: enumeração desativada, SMB indisponível]

## Medidas defensivas relacionadas

1. [Ex.: política de senha e MFA]
2. [Ex.: limitação/atraso de tentativas e política de bloqueio]
3. [Ex.: desativar FTP simples e restringir SMB por firewall]
4. [Ex.: alertas para falhas repetidas e revisão de logs]

## Conclusão

[Resuma o aprendizado, as limitações dos testes e quais medidas reduziriam o risco. Não generalize além do que o laboratório demonstrou.]

## Evidências

Adicione capturas de tela ou logs do laboratório em uma pasta `evidencias/`, removendo credenciais antes de compartilhar. Inclua a tela da configuração Host-Only, a enumeração, os resultados de cada cenário e a validação manual. Não inclua senhas pessoais, tokens de sessão ou dados de sistemas reais.
