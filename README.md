# Simulador de Escalas & Custo Real — Restaurantes

Calculadora web para simular o **custo real por colaborador** e comparar regimes de jornada (6x1, 5x2 Fixo, 5x2 Rotativo e 12x36) com os encargos da CLT.

Single-file, sem backend, sem dependencias. Abre direto no navegador.

## Funcionalidades

- **Quadro dinamico de colaboradores** — adiciona/remove funcionarios com salario base
- **Custo real por colaborador** — aplica FGTS, Ferias + 1/3, 13o e INSS/RAT sobre o salario
- **Comparativo de 4 regimes** — recalcula o headcount necessario para manter a mesma capacidade operacional
- **Regime tributario** — Simples Nacional vs Lucro Real/Presumido (INSS patronal)
- **Encargos parametrizaveis** — todos os percentuais editaveis em "Configuracoes avancadas"
- **Destaque automatico** do regime de menor custo + impacto financeiro mensal

## Stack

HTML · CSS · JavaScript puro (zero dependencias, zero API)

## Como rodar

Abra `index.html` no navegador. Nao precisa de servidor.

## Logica de calculo

```
Custo Real = Salario Base x (1 + FGTS + Ferias + 13o + INSS)
Capacidade = qtd_colaboradores x 44h (jornada 6x1)
Headcount(regime) = ceil(Capacidade / jornada_do_regime)
Custo(regime) = headcount x custo_medio  (+8% no 5x2 Rotativo p/ folguista)
```

> Ferramenta de simulacao — nao substitui consultoria contabil.
