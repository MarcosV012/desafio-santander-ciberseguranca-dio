# Exemplos ilustrativos de comandos

> **Importante:** os exemplos abaixo servem para explicar a sintaxe e o propósito de ferramentas. Não foram executados neste projeto. Não os utilize contra endereços ou serviços sem autorização expressa. Os endereços reservados para documentação ou os marcadores devem ser substituídos apenas dentro de um laboratório próprio e isolado.

## 1. Verificar informações de rede local

```bash
ip addr
```

Exibe interfaces e endereços IP configurados no sistema Linux.

## 2. Reconhecimento de serviços em laboratório autorizado

```bash
nmap -sV <IP_DO_ALVO_NO_LABORATORIO>
```

O parâmetro `-sV` solicita detecção de versões dos serviços encontrados. O reconhecimento deve respeitar o escopo autorizado.

## 3. Criar uma wordlist fictícia

```bash
printf '%s\\n' 'senha-de-exemplo-1' 'senha-de-exemplo-2' 'senha-de-exemplo-3' > senhas-teste.txt
```

Cria um arquivo didático com valores fictícios. Não use senhas reais ou pessoais em exemplos publicados.

## 4. Estrutura ilustrativa do Medusa

```bash
medusa -h <IP_DO_SERVIDOR_DE_LABORATORIO> -U <USUARIOS_DE_TESTE.txt> -P <SENHAS_DE_TESTE.txt> -M ftp
```

Interpretação dos elementos:
- `-h`: host definido no escopo do laboratório.
- `-U`: arquivo com usuários de teste.
- `-P`: arquivo com senhas de teste.
- `-M ftp`: seleciona o módulo FTP.

Este trecho documenta a estrutura geral de um comando. Não contém alvo real, credenciais reais ou resultado de autenticação. O uso da ferramenta deve ser limitado a um laboratório próprio e autorizado.

## 5. Consultar ajuda da ferramenta

```bash
medusa -h
```

A opção de ajuda apresenta informações de uso disponíveis na versão instalada. Consulte também a documentação do projeto para confirmar opções e módulos compatíveis.

## Nota sobre password spraying

O password spraying é um padrão de teste de autenticação que deve ser avaliado somente em contas de laboratório criadas para esse propósito. Neste projeto, o conceito é explicado sem fornecer uma sequência operacional para testar credenciais em múltiplas contas.
