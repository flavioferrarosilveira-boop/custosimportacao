# Roteiro de homologação fiscal — ImportCalc Brasil / transição 2027

**Status:** proposta de software, não publicada. Valores abaixo são resultados de testes com dados sintéticos; não constituem apuração fiscal nem orientação para recolhimento. A validação das alíquotas, bases, créditos e vigência cabe à equipe Fiscal/GTR.

## 1. Comparação com entradas idênticas nos dois períodos

### Bens — projeção de evolução tributária

Premissas de teste (R$): CIF 1.000,00; II 100,00; AFRMM 8,00; Siscomex 20,00; IPI 110,00; PIS 21,00; Cofins 96,50; ICMS original 300,00; despesas 0,00. Alíquotas ilustrativas: CBS 2027 10,4%, IBS 0,1%, IPI residual 10%.

| Componente (R$) | Jan–Fev | Mar–Dez |
|---|---:|---:|
| IPI | 110,00 | 110,00 |
| PIS | 21,00 | 0,00 |
| Cofins | 96,50 | 0,00 |
| ICMS estimado | 300,00 | 273,99 |
| CBS nominal | 117,31 | 117,31 |
| IBS nominal | 1,13 | 1,13 |
| CBS/IBS efetivamente somados ao custo | 0,00 | 118,44 |
| Custo total estimado | 1.655,50 | 1.630,43 |

### Serviços — projeção de evolução tributária

Premissas do teste unitário (R$): serviço 1.000,00; ISS 50,00; PIS 15,00; Cofins 65,00; IRRF, CIDE e IOF iguais a zero. CBS 2027 10,4% e IBS 0,1%. Os valores de PIS/Cofins já calculados são entradas sintéticas da função de projeção; não representam as alíquotas do formulário.

| Componente (R$) | Jan–Fev | Mar–Dez |
|---|---:|---:|
| ISS | 50,00 | 50,00 |
| PIS | 15,00 | 0,00 |
| Cofins | 65,00 | 0,00 |
| CBS nominal | 104,00 | 104,00 |
| IBS nominal | 1,00 | 1,00 |
| CBS/IBS efetivamente somados ao custo | 0,00 | 105,00 |
| Custo total estimado | 1.130,00 | 1.155,00 |

## 2. Casos reais para Fiscal/GTR validar

Usar dados anonimizados e registrar separadamente valores nominais e valores exigíveis. Não usar as premissas sintéticas acima como substituto de classificação ou decisão fiscal.

| Caso/período | Fato gerador e data | NCM/NBS, operação e regime/exceções | Base, alíquotas, créditos e suspensão | Tributos nominais esperados | Desembolso esperado | Conferência |
|---|---|---|---|---|---|---|
| Bens, Jan–Fev | | | | | | |
| Bens, Mar–Dez | | | | | | |
| Serviços, Jan–Fev | | | | | | |
| Serviços, Mar–Dez | | | | | | |

### Teste de fronteira — caso sintético (resultado em aberto)

- Bens importados definitivamente: DI/Duimp registrada em **26/02/2027**, mercadoria liberada em **02/03/2027**. Fiscal/despachante: identificar evento e data que regem cada tributo, incidência e eventuais ajustes na declaração, valores a destacar e desembolso por evento. Não preencher o resultado legal com um dos cenários isolados.
- Serviços: adiantamento em fevereiro, saldo e aceite em março. Fiscal: identificar datas relevantes, classificação, regime e valores por evento, inclusive retenções, destaque documental e recolhimento.
- Registrar os valores esperados para cada tributo somente após validação. A escolha de período no simulador é uma hipótese de análise; não corresponde automaticamente à data da compra, chegada prevista ou declaração.

## 3. Homologação técnica

- [x] Teste Node.js: `node reforma.test.cjs` — passou, com DOM e exportações simulados, incluindo troca Jan–Fev → Mar–Dez → Jan–Fev, valores e integridade da URL da fonte no CSV.
- [ ] Navegador: repetir a mudança de período em cada aba; verificar rótulos, valores, gráficos e campos habilitados.
- [ ] Exportações reais: abrir o CSV fiscal e os arquivos XLSX de bens e serviços; conferir valores e links em relação à interface.
- [ ] Fiscal/GTR: conferir os casos de fronteira acima e confirmar legislação e regras de transição vigentes, incluindo exceções, antes de liberar.
- [ ] Aprovação explícita de publicação. A versão principal permanece inalterada.

## 4. Referências para conferência

- [Comunicado conjunto RFB/CGIBS — adiamento da reforma tributária](https://www.gov.br/fazenda/pt-br/canais_atendimento/imprensa/notas-conjuntas/comite-gestor-do-IBS-e-receita-federal-emitem-comunicado-conjunto-sobre-adiamento-da-reforma-tributaria)
- [Nota da PGFN sobre a vigência da decisão (atualizada em 28/12/2026)](https://www.gov.br/fazenda/pt-br/canais_atendimento/imprensa/notas-a-imprensa/2026/dezembro/pgfn-reafirma-seguranca-juridica-e-pleno-cumprimento-da-decisao-do-stf-sobre-o-cronograma-da-reforma-tributaria-do-consumo/)
- [LC 214/2025, art. 67 — momento de apuração em importação de bens](https://legis.senado.gov.br/norma/40180341/publicacao/40181429)
- [Resolução do Senado Federal nº 61/2026](https://legis.senado.leg.br/norma/44612226/publicacao/44616287)

Segundo a PGFN, a decisão permanece eficaz enquanto o referendo está pendente. Conferir eventual revisão plenária e atualizações oficiais na data da homologação. A taxa efetiva de CBS adotada é uma premissa geral editável, não uma regra universal por contribuinte ou produto.
