# 05 – Cenário de estudo: SMB, enumeração e password spraying

## Objetivo

Entender os riscos de autenticação em serviços SMB e a relação entre enumeração de usuários e password spraying.

## O que é SMB?

SMB é um protocolo de rede usado principalmente para compartilhar arquivos, impressoras e outros recursos. Em ambientes corporativos, permissões incorretas ou configurações antigas podem expor informações e recursos além do necessário.

## Enumeração de usuários

A enumeração ocorre quando um serviço ou aplicação permite descobrir nomes de contas válidas. Essa informação pode facilitar ataques posteriores. Por isso, sistemas devem limitar a exposição de informações de diretório e proteger interfaces de autenticação.

## Password spraying

O password spraying consiste em testar uma senha comum contra várias contas, em vez de testar muitas senhas contra uma única conta. O método pode tentar evitar bloqueios individuais, mas padrões distribuídos de falhas podem ser identificados por correlação de logs.

## Fluxo de análise defensiva

1. Confirmar o escopo e a autorização para avaliar o ambiente.
2. Revisar quais versões e configurações SMB estão habilitadas.
3. Verificar se o acesso anônimo ou convidado está desabilitado quando não é necessário.
4. Revisar permissões de compartilhamentos e grupos.
5. Avaliar políticas de senha, MFA onde aplicável e proteção de contas.
6. Correlacionar eventos de autenticação para identificar falhas distribuídas entre várias contas.
7. Documentar riscos e recomendações.

## Recomendações

- Desabilitar SMBv1 quando não houver dependência legítima.
- Manter sistemas atualizados.
- Restringir SMB às redes e dispositivos que realmente precisam dele.
- Aplicar privilégio mínimo aos compartilhamentos.
- Desabilitar acesso Guest/anônimo quando desnecessário.
- Usar políticas de senha robustas e MFA nos pontos de acesso compatíveis.
- Monitorar falhas de autenticação distribuídas e alterações de permissões.

## Reflexão

A proteção não deve observar apenas muitas falhas em uma conta. Uma sequência de poucas falhas em várias contas pode ser igualmente suspeita. A análise precisa considerar usuário, origem, horário, serviço e padrão de comportamento.
