# Quebra-cabeças e lógica · Guia de estudo · ARA 3384

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Planeja uma rotina leve de estudo de desafios de lógica: sessões, exercícios, revisão e meta de sequência.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planeja uma rotina leve de estudo de desafios de lógica: sessões, exercícios, revisão e meta de sequência. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Sessões curtas repetidas vencem sessões heroicas puladas.
- É na revisão que a memória se constrói de verdade.
- Conte exercícios feitos, não horas estimadas.
- Termine cada sessão escrevendo o primeiro exercício de amanhã.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:33840> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Sessões por semana** = `4.0`
- **Minutos por sessão** = `30.0`
- **Exercícios por sessão** = `8.0`
- **Parcela de revisão (%)** = `25.0`

Saídas:

- **Horas por semana**: `2.0`
- **Exercícios por semana**: `32.0`
- **Revisão (min/semana)**: `30.0`
- **Meta de 4 semanas (sessões)**: `16.0`

```console
$ ./bin/ara3384 demo
Puzzles & Logic Study Coach
{"agent": "ara3384", "name": "Puzzles & Logic Study Coach", "inputs": [4.0, 30.0, 8.0, 25.0], "result": [2.0, 32.0, 30.0, 16.0]}
$ ./bin/ara3384 calculate 4.0 30.0 8.0 25.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3384","port":33840}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

É um auxílio lúdico de aprendizagem: as fórmulas são exatas para o modelo mostrado (passos aritméticos, ajuste quadrático de padrão, geometria de quadrado/círculo), mas padrões reais podem quebrar o modelo. Probabilidade aqui é para dados, moedas e brincadeira em sala — nunca dica de aposta. Confira resultados surpreendentes à mão; é aí que mora o aprendizado.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
