# 01 – Fundamentos: força bruta, password spraying e autenticação

## 1. Autenticação

Autenticação é o processo de verificar se uma pessoa, serviço ou dispositivo é realmente quem afirma ser. Em geral, pode envolver algo que a pessoa sabe (senha), algo que possui (token ou celular) ou algo que é (característica biométrica).

A senha continua sendo um mecanismo comum, mas seu uso isolado pode ser insuficiente quando é fraca, reutilizada ou exposta. A autenticação multifator (MFA) acrescenta uma camada adicional.

## 2. Ataque de força bruta

Um ataque de força bruta consiste em testar sistematicamente diferentes combinações de credenciais até encontrar uma combinação válida. Dependendo do método, o atacante pode variar muitas senhas para uma conta ou testar combinações de usuários e senhas.

O risco aumenta quando o serviço não limita tentativas, aceita senhas previsíveis ou não monitora falhas de autenticação.

## 3. Password spraying

No password spraying, em vez de testar muitas senhas contra uma única conta, testa-se uma senha comum em várias contas. A técnica procura reduzir a chance de bloqueio por conta, mas continua gerando sinais que podem ser detectados quando os registros de autenticação são analisados em conjunto.

**Diferença principal:**
- Força bruta tradicional: muitas senhas podem ser testadas contra uma conta.
- Password spraying: uma ou poucas senhas são testadas em várias contas.

## 4. Enumeração de usuários

Enumeração é a descoberta ou confirmação de nomes de usuários válidos. Aplicações podem revelar essa informação por mensagens diferentes, como “usuário inexistente” e “senha incorreta”, ou por diferenças de comportamento e tempo de resposta.

Uma aplicação mais segura apresenta mensagens genéricas e registra detalhes internamente para a equipe de segurança.

## 5. Wordlists

Wordlist é um arquivo de texto com entradas que podem representar nomes de usuários, senhas ou outros valores usados em avaliações autorizadas. Em um estudo, uma lista pequena e fictícia ajuda a explicar o conceito sem utilizar credenciais reais.

Uma wordlist não deve conter senhas de pessoas reais nem ser usada contra serviços sem autorização.

## 6. Fatores que facilitam ataques

- Senhas curtas, comuns ou previsíveis.
- Reutilização da mesma senha em vários serviços.
- Ausência de MFA.
- Falta de limitação e monitoramento de tentativas.
- Serviços expostos sem necessidade.
- Mensagens de erro que permitem enumerar contas.

## 7. Reflexão

A segurança de autenticação não depende apenas de escolher uma senha complexa. É necessário combinar políticas adequadas, MFA, limitação de tentativas, monitoramento, proteção de credenciais e resposta a incidentes.
