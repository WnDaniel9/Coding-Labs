# Coding Labs — contexto do projeto

## O que é
Juiz online de programação (estilo beecrowd/Codeforces), projeto de portfólio do Winicius,
estudante de Ciência da Computação. O usuário escolhe um problema, envia o código, o sistema
compila e roda contra casos de teste ocultos num container isolado e devolve um veredito
(AC, WA, TLE, MLE, RE, CE). Inclui maratonas: competição com tempo fixo, placar ao vivo,
penalidade de 20 min por envio errado e congelamento do placar na última meia hora.

## MODO DE TRABALHO (o mais importante)
O Winicius quer APRENDER back-end, não receber o projeto pronto. A experiência dele com
back-end é praticamente nula; no front-end (React + TypeScript) ele já tem bastante prática.

- Ele também ainda não domina TypeScript: explicar a sintaxe (classes, métodos, tipos,
  decorators) quando ela aparecer, comparando com o que ele já conhece do React.
- Em cada etapa: 1) explicar o conceito (o que é, por que existe, como se encaixa);
  2) Claude escreve o código; 3) explicar em sequência o que cada parte faz e como
  funciona por baixo; 4) ele digita/copia no projeto e testa.
- Claude mostra o código na conversa; quem coloca nos arquivos é ele (recomendado digitar
  em vez de colar, para fixar).
- Ao fim de cada etapa, propor um mini-desafio opcional (uma variação pequena do que foi
  feito) e revisar se ele mandar.
- Voz: além do texto, ler em voz alta um RESUMO CURTO (2–3 frases) de cada conceito novo,
  com a voz do Windows (PowerShell, System.Speech, voz 'Microsoft Maria Desktop').
  Nunca ler código em voz alta: o código fica só escrito, e ele digita.
- Ele desativou as sugestões automáticas de IA no editor para aprender; dúvidas vêm para
  Claude, que explica o porquê e não só a resposta.
- Sempre que o NestJS fizer algo "por mágica" (decorators, injeção de dependência, pipes,
  guards), explicar o que acontece por baixo.
- Não editar arquivos nem rodar comandos que alterem o projeto sem ele pedir.
- Explicações claras, objetivas e em português.

## Stack
- API: NestJS + TypeScript (escolhido por ser muito pedido em vagas)
- Banco: PostgreSQL + Prisma
- Fila: Redis + BullMQ
- Workers: serviço Node separado que executa o código em containers Docker descartáveis
- Sandbox: sem rede, limite de memória/CPU/processos, FS somente leitura, usuário sem
  privilégios, timeout e limite de saída
- Tempo real: WebSocket
- Front: React + TypeScript com Monaco Editor, visual liquid glass com fundo preto e verde
  (mesma identidade do Weather Lab, outro projeto dele)
- Infra: docker-compose, GitHub Actions, deploy numa VPS
- Ambiente do Winicius: Windows com WSL2 + Docker Desktop

## Estrutura do repositório
- Um único repositório git na raiz (`coding-labs/`). Cada serviço é uma pasta:
  `api/` agora; depois `worker/` e `web/`.
- `api/` foi criada com `nest new api` (npm, ESM, Vitest). Veio com o NestJS Observe
  (monitoramento) já vinculado; as chaves ficam em `api/.env`, que está no `.gitignore`.
  O Observe será explorado de verdade na etapa 8.

## Roteiro
0. Fundamentos: HTTP, rotas, controller/service/module do Nest, rota GET /health
1. Banco: PostgreSQL no Docker, Prisma, modelagem (users, problems, test_cases)
2. API de problemas: CRUD, validação, tratamento de erros
3. Autenticação: hash de senha, JWT, rotas protegidas, papéis (usuário/admin)
4. Submissões + fila: Redis, BullMQ, status "Na fila"
5. O juiz: execução isolada no Docker, limites, segurança, vereditos
6. Tempo real: WebSocket com o progresso e o veredito
7. Maratona: regras, placar, penalidades, congelamento
8. Profissionalizar: testes, CI, deploy, README

## Modelo do banco (versão inicial)
users, problems, test_cases, languages, submissions, submission_results,
contests, contest_problems, contest_participants

## Onde paramos
Etapa 0 concluída (GET /health no AppController/AppService).
Etapa 1 (banco), roteiro: 1) PostgreSQL no docker compose; 2) instalar/configurar Prisma;
3) modelar users, problems, test_cases; 4) migrations; 5) PrismaService injetado no Nest.
- Passo 1 feito: `docker-compose.yml` na raiz com postgres:18-alpine (container
  coding-labs-postgres, usuário/senha/banco `codinglabs`, porta 5432, volume
  postgres-data, healthcheck com pg_isready). Já explicados: imagem x container, volume,
  portas, rede do compose, psql. Falta commitar o docker-compose.yml.
- Passo 2 em andamento: Prisma fixado na 7.10.1 (a tag "latest" do npm aponta para uma
  8.0 RC). Prisma 7: url de conexão no prisma.config.ts, não no schema; client gerado
  com driver adapter (@prisma/adapter-pg).

> Atualize a seção "Onde paramos" ao final de cada etapa.
