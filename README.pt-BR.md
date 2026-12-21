# Relógios e horas · Estimador de ritmo e descanso · ARA 3713

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Estima o ritmo em dias de relógio: totais de atividade e descanso, parcela ativa do dia e índice de esforço a partir das suas horas.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Estima o ritmo em dias de relógio: totais de atividade e descanso, parcela ativa do dia e índice de esforço a partir das suas horas. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Ativo mais descanso raramente soma 24: o resto é refeição, deslocamento e vida.
- O total de descanso é o número a proteger primeiro quando a agenda aperta.
- Índice de esforço é estimativa de planejamento, não medida médica.
- Ciclos de sono duram em média uns 90 minutos, com variação pessoal ampla.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:37130> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Horas ativas por dia** = `10.0`
- **Dias** = `30.0`
- **Horas de descanso por dia** = `7.0`
- **Intensidade (1-10)** = `5.0`

Saídas:

- **Horas ativas totais**: `300.0`
- **Horas de descanso totais**: `210.0`
- **Parcela ativa do dia (%)**: `41.67`
- **Índice de esforço**: `80.0`

```console
$ ./bin/ara3713 demo
Clocks & Hours Rhythm & Rest Estimator
{"agent": "ara3713", "name": "Clocks & Hours Rhythm & Rest Estimator", "inputs": [10.0, 30.0, 7.0, 5.0], "result": [300.0, 210.0, 41.67, 80.0]}
$ ./bin/ara3713 calculate 10.0 30.0 7.0 5.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3713","port":37130}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento, não relógio ao vivo: este agente não tem sincronização de calendário, banco de fusos nem dados ao vivo - cada período, ciclo, fuso e hora é um número que você digita, e a demo usa datas fixas (dia do ano inicial 15, hora 9) para resultados determinísticos offline. A conta de datas é contagem gregoriana proléptica no modelo declarado; feriados reais, horário de verão, calendários históricos e astronomia pedem fontes oficiais.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (37xx · Time, Calendars & Cycles).
