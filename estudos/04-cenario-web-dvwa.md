# 04 – Cenário de estudo: autenticação web e DVWA

## Objetivo

Estudar como formulários de login podem ser afetados por tentativas automatizadas e quais controles reduzem esse risco.

## Riscos comuns

- Ausência de limitação de tentativas.
- Senhas fracas ou reutilizadas.
- Mensagens de erro que revelam se o usuário existe.
- Sessões mal protegidas.
- Ausência de MFA.
- Falta de alertas para comportamentos anormais.

## O papel do DVWA

DVWA é uma aplicação deliberadamente vulnerável criada para treinamento. Ela permite estudar falhas de segurança web em um ambiente controlado. Seu nível de segurança configurável ajuda a compreender como a implementação de controles altera o risco.

## Fluxo de avaliação

1. Instalar o DVWA somente em ambiente local e isolado.
2. Confirmar que a aplicação não está acessível pela internet.
3. Ler a documentação e identificar o módulo de autenticação ou a funcionalidade didática pertinente.
4. Observar as respostas de falha e sucesso com contas de teste.
5. Verificar se há limitação de tentativas, atraso progressivo, MFA e proteção de sessão.
6. Documentar a configuração e as medidas recomendadas.

## Exemplos de controles defensivos

- Mensagem genérica, como “Não foi possível autenticar”, sem revelar se o usuário existe.
- Limitação de tentativas por conta e por origem, com cuidado para não permitir negação de serviço por bloqueio abusivo.
- Atraso progressivo ou mecanismos de detecção adaptativa.
- MFA, especialmente para contas privilegiadas.
- Cookies de sessão com atributos `Secure`, `HttpOnly` e `SameSite`, conforme o contexto.
- Proteção contra automação abusiva e alertas de comportamento anômalo.

## Reflexão

Um formulário de login é uma porta de entrada para a aplicação. A proteção precisa ser implementada no servidor; esconder um botão ou validar apenas no navegador não impede tentativas automatizadas.
