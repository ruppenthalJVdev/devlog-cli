# devlog

![CI](https://github.com/ruppenthalJVdev/devlog-cli/actions/workflows/ci.yml/badge.svg)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node](https://img.shields.io/badge/Node-20%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Tests](https://img.shields.io/badge/tests-42%20passing-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

CLI em **TypeScript** para registrar sessões de estudo e acompanhar a evolução no tempo — total de horas, média por sessão, distribuição por assunto e sequência de dias estudados.

Projeto de estudo para praticar tipagem estática, testes unitários, persistência segura e design de CLIs no ecossistema JavaScript/Node.js.

> **Nota honesta:** este projeto foi gerado com apoio de um agente de IA, para teste e estudo. TypeScript é um interesse pessoal meu, ainda em aprendizado — minha base hoje é JavaScript básico. Estou revisando e aprendendo cada parte dele.

## 📸 Exemplo de saída

```text
$ devlog stats

📊 Resumo de estudos

Total:        2h 45min em 3 sessões
Média:        55min por sessão
Dias ativos:  2
Esta semana:  2h 45min
Últimas 4sem: 2h 45min

Por assunto:
  TypeScript  1h 30min ██████████ 100%
  Python      1h 15min ████████ 83%

Últimos dias:
  2026-10-03  2h 15min  (2x)
  2026-10-02  30min     (1x)

Sequência atual: 2 dia(s) · recorde: 2 dia(s)
```

## 🎯 O problema que resolve

"Eu estudei bastante essa semana?" é uma pergunta que quase ninguém consegue responder com precisão. Aplicativos de produtividade pedem login, cobram assinatura e exigem preencher formulários. O `devlog` registra em um comando e responde na hora, offline, com os dados em um arquivo JSON legível no seu próprio computador.

## ✨ Funcionalidades

- ✅ Registro rápido: `devlog add "Python" --minutes 45`
- ✅ Relatório com total, média, dias ativos e tempo da semana e das últimas 4 semanas
- ✅ Distribuição de tempo por assunto com barra visual proporcional
- ✅ **Sequência (streak)** de dias consecutivos, com recorde histórico
- ✅ Filtros por assunto (`--topic`) e por intervalo de datas (`--from` / `--to`)
- ✅ Persistência em JSON versionado com validação de esquema (Zod)
- ✅ Escrita **atômica** em arquivo — evita corromper o histórico em caso de interrupção
- ✅ Tratamento de erros com mensagens claras e código de saída diferente de zero
- ✅ 42 testes unitários cobrindo datas, estatísticas e persistência
- ✅ CI no GitHub Actions em Node 20 e 22 (typecheck, build, testes e `npm audit`)

## 🛠️ Tecnologias

| Camada | Tecnologia |
| :--- | :--- |
| Linguagem | TypeScript 5.9 (`strict` + `noUncheckedIndexedAccess`) |
| Runtime | Node.js 20+ (ESM nativo) |
| CLI | Commander |
| Validação | Zod |
| Testes | Vitest |
| Persistência | JSON em disco com escrita atômica |

## 🏗️ Estrutura do projeto

```text
devlog-cli/
├── src/
│   ├── index.ts          # ponto de entrada e definição dos comandos
│   ├── dates.ts          # utilitários de data em YYYY-MM-DD local
│   ├── stats.ts          # funções puras de agregação e streak
│   ├── storage.ts        # leitura/escrita atômica e validação com Zod
│   ├── format.ts         # renderização das tabelas e do relatório
│   └── types.ts          # tipos de domínio
├── tests/
│   ├── dates.test.ts     # 8 testes — viradas de mês, ano, bissexto
│   ├── stats.test.ts     # 15 testes — streaks e agregações
│   └── storage.test.ts   # 19 testes — round-trip e erros de arquivo
└── .github/workflows/ci.yml
```

## 🚀 Como executar

**Pré-requisitos:** Node.js 20 ou superior.

```bash
# Clone e entre na pasta
git clone https://github.com/ruppenthalJVdev/devlog-cli.git
cd devlog-cli

# Instale as dependências
npm install

# Rode em modo desenvolvimento
npm run dev -- stats
```

Para instalar como comando global (`devlog`):

```bash
npm run build
npm link
devlog --help
```

## 📡 Comandos

| Comando | Opções principais | Descrição |
| :--- | :--- | :--- |
| `devlog add <topic>` | `-m, --minutes <n>` (padrão `30`), `-d, --date <YYYY-MM-DD>`, `-n, --note <texto>` | Registra uma nova sessão de estudo |
| `devlog list` | `-t, --topic <nome>`, `-f, --from <YYYY-MM-DD>`, `--to <YYYY-MM-DD>` | Lista sessões em tabela com filtros opcionais |
| `devlog stats` | — | Exibe resumo geral, gráfico por assunto, últimos dias e streak |
| `devlog topics` | — | Lista os assuntos ordenados pelo tempo total estudado |
| `devlog remove <id>` | — | Remove uma sessão pelo ID |
| `devlog where` | — | Mostra o caminho do arquivo de dados em uso |

### Exemplos

```bash
# Registrar uma sessão
devlog add "Python" --minutes 45 --note "SQLAlchemy e consultas"

# Registrar com outra data
devlog add "TypeScript" --minutes 90 --date 2026-10-01

# Ver todas as sessões
devlog list

# Filtrar por assunto ou período
devlog list --topic python
devlog list --from 2026-10-01 --to 2026-10-31

# Relatório completo e tempo por assunto
devlog stats
devlog topics

# Remover uma sessão e ver onde os dados ficam salvos
devlog remove 3
devlog where
```

Os dados são gravados em `~/.devlog/sessions.json`. Para usar outro caminho (útil em testes e sandboxes), defina a variável de ambiente:

```bash
DEVLOG_PATH=/caminho/meu/arquivo.json devlog stats
```

## 🧪 Testes e qualidade

```bash
npm test                       # roda os 42 testes unitários
npm run test:watch             # modo watch
npm run typecheck              # verificação de tipos estrita
npm run build                  # compila para dist/
npm audit --audit-level=high   # auditoria de dependências (como no CI)
```

## 🧠 Decisões de projeto

- **JSON em vez de SQLite:** o formato é legível, versionável com Git e dispensa dependência nativa — importante para um CLI leve. O schema versionado (`version: 1`) facilita evoluções ou migração futura.
- **Escrita atômica:** os dados são escritos em `arquivo.tmp` e depois renomeados com `renameSync`, operação atômica no mesmo filesystem. Uma interrupção no meio da escrita não corrompe o histórico.
- **Datas em `YYYY-MM-DD` local, nunca em UTC:** em UTC, uma sessão estudada às 22h no horário de Brasília (UTC-3) cairia no relatório do dia seguinte.
- **Estatísticas como funções puras:** `stats.ts` não toca em disco nem no relógio — recebe sessões e a data de referência por parâmetro, tornando os testes determinísticos.
- **Streak tolerante a um dia em andamento:** se você ainda não estudou hoje, mas estudou ontem, a sequência continua ativa — zerar antes de o dia terminar desincentivaria em vez de medir constância.
- **Erros tratados explicitamente:** entradas inválidas saem com código `1` e mensagem legível, em vez de stack trace bruto.

## 📄 Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).

## 👤 Autor

**João Victor Amaral Ruppenthal** — [@ruppenthalJVdev](https://github.com/ruppenthalJVdev) · [LinkedIn](https://www.linkedin.com/in/jo%C3%A3o-victor-ruppenthal-3987602a9)

Este projeto faz parte dos meus estudos em Engenharia de Software e Desenvolvimento Back-End. Contribuições e feedbacks técnicos são bem-vindos!
