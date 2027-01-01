# ImportCalc Brasil 🌍

**Simulador profissional de custos de importação para o Brasil — Bens e Serviços**

> Acesse: `https://seu-usuario.github.io/importcalc-brasil`

Ferramenta web de página única (HTML puro), sem instalação, sem servidor e sem chave de API. Funciona em qualquer navegador, no computador ou no celular.

---

## Funcionalidades

### Importação de Bens (Mercadorias)
- **Landed Cost completo** — CIF + II + IPI + PIS + COFINS + AFRMM + ICMS + DUIMP
- **11 Incoterms® 2020** com campos dinâmicos por incoterm
- **Autocomplete de NCM** via BrasilAPI + Portal Único SISCOMEX + base local
- **Cotações automáticas** (USD, EUR, GBP, CNY, JPY, ARS) e lista completa de moedas
- **Regimes tributários** por imposto: Integral, Redução, Suspensão (Drawback), Isenção, Não Incidência — incluindo AFRMM
- **Rateio** de frete/seguro/DUIMP por peso líquido ou valor FOB
- **Seguro** por valor fixo ou percentual
- **Mapa de rota** interativo e frete de referência por modal

### Importação de Serviços
- Cálculo de **ISS, PIS, COFINS, IRRF, CIDE e IOF-Câmbio**
- **Gross-up** opcional (importador assume os tributos retidos)
- **44 tipos de serviço** (atalhos + 40 grupos da Lista de Serviços da LC 116/2003)
- **Regime tributário por imposto** (Integral, Redução, Suspensão, Isenção, Não Incidência)
- **Tratados de bitributação** — 42 países, com redução/isenção do IRRF
- **Regras de não incidência** documentadas (ISS, PIS/COFINS, CIDE)
- **Paraíso fiscal** (IRRF 25%)

### Reforma Tributária (EC 132/2023 · LC 214/2025)
- Simulação **CBS + IBS** para bens e serviços (cálculo "por fora")
- **Fases de transição 2025 → 2033** com cálculo proporcional
- Gráficos comparativos Atual × Reforma e por fase


### Períodos de 2027 — revisão de 28/12/2026
A decisão homologada no STF, com eficácia imediata e sujeita a referendo do Plenário, adiou o recolhimento de CBS, das novas alíquotas de IBS e do IS para 01/03/2027.

| Período | Tratamento simulado (regime geral) |
|---|---|
| 01/01–28/02/2027 | PIS/Cofins-Importação e IPI segundo o regime anterior; CBS/IBS nominais de teste separados do desembolso; IS não recolhido. |
| 01/03–31/12/2027 | CBS e IBS recolhíveis; CBS efetiva geral padrão de 10,4% (referência de 10,5% menos 0,1 p.p.), ajustável, e IBS de 0,1%; IPI residual parametrizado e IS quando aplicável. |

O período pode ser selecionado nas abas Simulação fiscal, Reforma Tributária e Serviços. A memória CSV distingue tributos recolhíveis dos valores de teste; o Excel da Reforma inclui projeção por período, mantendo o comparativo detalhado de 2033. Os demais anos permanecem projeções com parâmetros configuráveis. A simulação não determina obrigações de uma declaração real: o cronograma dos documentos fiscais não é o cronograma do recolhimento. Verifique fato gerador, NCM, regime, bases, reduções e exceções com a equipe fiscal e o despachante.

Fontes: [Comunicado conjunto RFB/CGIBS de 23/12/2026](https://www.gov.br/fazenda/pt-br/canais_atendimento/imprensa/notas-conjuntas/comite-gestor-do-IBS-e-receita-federal-emitem-comunicado-conjunto-sobre-adiamento-da-reforma-tributaria) · [Resolução do Senado nº 61/2026](https://legis.senado.leg.br/norma/44612226/publicacao/44616287).

Testes de regressão: `node reforma.test.cjs` (cálculos, formulário fiscal em DOM simulado e memória CSV/Excel simulada; não substitui teste em navegador real nem validação tributária).

### Geral
- **Exportação PDF e Excel** (bens, reforma e serviços)
- **Painel BI** com 8 gráficos (Chart.js)
- **Manual de Preenchimento** e **Manual de Cálculos** integrados
- **Responsivo** — compatível com celular em qualquer navegador

---

## Abas

| Aba | Descrição |
|---|---|
| ⚙ Operação | Incoterm, modal, origem, câmbio, frete, seguro, mapa de rota |
| 📦 Carga | Itens com NCM autocomplete, regimes tributários, alíquotas |
| 🧾 Despesas | Despesas operacionais por modal com taxa individual |
| 🧮 Custo Detalhado | Resultado completo em tempo real |
| 📄 Custo Final | Relatório profissional para PDF/Excel |
| ⚡ Reforma Tributária | Simulação EC 132/2023 CBS+IBS com comparativo e fases |
| 🌐 Serviços | Importação de serviços do exterior (ISS, PIS, COFINS, IRRF, CIDE, IOF) |
| 📊 Gráficos | Painel BI executivo |

---

## Metodologia de Cálculo

| Tributo | Base Legal |
|---|---|
| II — Imposto de Importação | Art. 20 CTN · Dec.-Lei 37/1966 |
| IPI | Art. 47 CTN · Dec. 11.158/2022 |
| PIS / COFINS-Importação (bens) | Lei 10.865/2004 art. 7º I |
| AFRMM (modal marítimo) | Lei 10.893/2004 art. 6º — 8% s/ frete |
| ICMS — cálculo por dentro | LC 87/1996 art. 13 §1º |
| Taxa DUIMP/SISCOMEX | Portaria ME 4.131/2021 |
| Valoração Aduaneira | Decreto 6.759/2009 — Acordo GATT/OMC |
| ISS (serviços) | LC 116/2003 |
| PIS / COFINS-Importação (serviços) | Lei 10.865/2004 art. 7º II |
| CIDE | Lei 10.168/2000 + Dec. 4.195/2002 |
| IRRF | RIR/2018 · IN SRF 1.455/2014 |
| IOF-Câmbio | Dec. 6.306/2007 |
| CBS / IBS (Reforma) | EC 132/2023 · LC 214/2025 |

---

## Como Publicar no GitHub Pages

1. Crie um repositório público no GitHub
2. Faça upload de `index.html` e `README.md` na raiz (e a pasta `.github` se quiser deploy automático)
3. Vá em **Settings → Pages → Source → Deploy from branch → main → / (root)**
4. Aguarde ~1 minuto → acesse `https://seu-usuario.github.io/nome-do-repositorio`

O workflow em `.github/workflows/pages.yml` também faz deploy automático a cada push na branch main.

---

## Dependências (CDN — sem instalação)

| Biblioteca | Uso |
|---|---|
| Chart.js 4.4.1 | Gráficos BI |
| SheetJS 0.18.5 | Exportação Excel (com fallback de CDN) |
| Leaflet.js 1.9.4 | Mapa de rota |
| Tabler Icons 3.7 | Ícones |
| Google Fonts | Tipografia |
| ExchangeRate-API | Cotações automáticas |
| BrasilAPI / Portal Único SISCOMEX | Autocomplete NCM |

Todas gratuitas, sem chave de API, com tratamento de falha (a ferramenta funciona mesmo offline para os cálculos).

---

## Aviso

Ferramenta de caráter **estimativo e gerencial**. As alíquotas de CBS/IBS são estimativas sujeitas à definição final em lei. A tributação de serviços envolve interpretação caso a caso e discussão judicial. Confirme sempre com um contador ou advogado tributarista antes de uma operação real.

---

## Licença

MIT — uso livre para fins comerciais e educacionais.

---

*ImportCalc Brasil · Desenvolvido com Claude (Anthropic)*
