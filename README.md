# Superbadge Authentication Governance

![Badge do projeto](doc/imagens/badge.png)

Projeto de apoio para o Trailhead Superbadge **Authentication Governance**, com os metadados mínimos recuperados da org do desafio e versionados em Salesforce DX.

## Autor

Leandro da Silva Stampini



## Objetivo

![Logo](doc/imagens/logo.png)

O desafio valida governanca de autenticacao na org Salesforce, incluindo monitoramento de login, SSO/MFA e bloqueio de sessoes concorrentes.

## Metadado versionado

O retrieve final manteve somente o componente necessario para documentar o Challenge 3:

- Flow: `Concurrent_User_Authentication_Login_Flow`

O Flow contem a acao `AlertAdmins` antes da tela `Block`, com assunto e corpo baseados nos recursos do Flow e destinatario:

```text
Security@CloudNineCreditLines.example.com
```

Os relatorios foram configurados na org para o desafio, mas nao foram retornados pela Metadata API desta sessao. Por isso, nao foram adicionados ao repositorio local.

## Estrutura

```text
force-app/main/default/flows/
  Concurrent_User_Authentication_Login_Flow.flow-meta.xml

manifest/
  package.xml

doc/imagens/
  badge.png
  logo.png
  mascote.png
  congratulations.png
```

## Passo a passo

![Mascote](doc/imagens/mascote.png)

### 1. Autenticar a org

```powershell
sf org login access-token --instance-url https://everymind-3f1-dev-ed.develop.my.salesforce.com --alias auth-gov-lss21-admin --set-default
```

### 2. Recuperar o metadado

```powershell
sf project retrieve start --target-org auth-gov-lss21-admin --manifest manifest/package.xml --ignore-conflicts
```

### 3. Conferir o Flow

```powershell
git status --short
```

O arquivo principal fica em:

```text
force-app/main/default/flows/Concurrent_User_Authentication_Login_Flow.flow-meta.xml
```

## Checklist do Challenge 3

Antes de validar o desafio no Trailhead, confira na org:

- O Flow `Concurrent User Authentication Login Flow` esta ativo.
- A acao `AlertAdmins` esta no caminho de bloqueio antes da tela `Block`.
- A acao usa o subject `{!EmailSubject}`.
- A acao usa o body `{!EmailBody}`.
- A lista de destinatarios contem `Security@CloudNineCreditLines.example.com`.
- A tela `Block` continua exibindo a mensagem de bloqueio.
- O caminho de bloqueio continua atribuindo `LoginFlow_ForceLogout = true`.

## Resultado

![Congratulations](doc/imagens/congratulations.png)

Este repositorio contem apenas os arquivos essenciais para registrar a solucao do desafio, sem exportar configuracoes desnecessarias da org.

## Licenca

Este projeto esta licenciado sob a licenca MIT. Consulte o arquivo [LICENSE](LICENSE).
