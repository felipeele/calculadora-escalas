# Simulador de Escalas & Custo Real — Hub dos Restaurantes

Calculadora web para simular o **custo real por colaborador** e comparar o impacto financeiro de migrar do regime 6x1 para 5x2 Fixo, 5x2 Rotativo ou 12x36, com encargos da CLT.

Single-file, sem backend, sem dependências, zero PII. Abre direto no navegador.

## Funcionalidades

- **Dois modos de entrada** — rápido (qtd. colaboradores + salário médio) ou detalhado (cadastro individual)
- **Jornada 5x2 editável** — default 40h/semana
- **Custo real por colaborador** — aplica FGTS, Férias + 1/3, 13º e INSS/RAT sobre o salário
- **Encargos extras parametrizáveis** — adicional noturno, DSR, rescisão/multa FGTS, HE 6x1 (domingo/feriado), VT e VR
- **Comparativo de 4 regimes** — recalcula o headcount necessário pra manter a mesma capacidade operacional, com custo mensal e anual
- **Regime tributário** — Simples Nacional vs Lucro Real/Presumido (INSS patronal)
- **Destaque automático** do regime de menor custo + economia/aumento mensal, anual e quantas contratações/reduções o ajuste exige

## Stack

HTML · CSS · JavaScript puro (zero dependências, zero API, zero CDN). Identidade visual igual ao painel comercial do Hub (Segoe UI, slate `#0f172a`, indigo `#6366f1`/roxo `#7c3aed`, verde `#22d3a0`).

## Como rodar

Abra `index.html` no navegador. Não precisa de servidor.

## Lógica de cálculo

```
Custo Real = Salário Base x (1 + FGTS + Férias + 13º + INSS + Noturno + DSR + Rescisão/Multa FGTS)
Capacidade = qtd_colaboradores x 44h (jornada 6x1)
Headcount(regime) = ceil(Capacidade / jornada_do_regime)
Custo(regime) = headcount x custo_medio_salarial + headcount x (VT + VR)
  6x1 aplica + HE 6x1 (domingo/feriado)
  5x2 Rotativo aplica +8% de folguista
```

> Ferramenta de simulação — não substitui consultoria contábil e trabalhista. Valores default dos encargos extras são editáveis por cliente.
