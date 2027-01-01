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

- Bens importados definitivamente: Duimp registrada em **26/02/2027**, mercadoria liberada em **02/03/2027**. Fiscal/despachante: identificar evento e data que regem cada tributo, incidência e eventuais ajustes na declaração, valores a destacar e desembolso por evento. Não preencher o resultado legal com um dos cenários isolados.
- Serviços: adiantamento em fevereiro, saldo e aceite em março. Fiscal: identificar datas relevantes, classificação, regime e valores por evento, inclusive retenções, destaque documental e recolhimento.
- Registrar os valores esperados para cada tributo somente após validação. A escolha de período no simulador é uma hipótese de análise; não corresponde automaticamente à data da compra, chegada prevista ou declaração.

### Componentes adicionais da base de importação — caso de março (pendente)

Simular mercadoria no regime comum com uma taxa de avaliação da conformidade de R$ 100,00, incidente até a liberação e já contabilizada uma única vez nas despesas. Se o Fiscal/despachante confirmar que a taxa se enquadra no Ato Conjunto RFB/CGIBS nº 19/2026, ela também integra a base do IBS/CBS. Mantendo os demais valores fixos, o efeito isolado na base é de +R$ 100,00, na CBS de +R$ 10,40 e no IBS de +R$ 0,10, às alíquotas gerais usadas no teste.

A versão proposta ainda não distingue esse componente das despesas ordinárias para a base CBS/IBS. O ajuste existente é exclusivo do ICMS. Não duplicar o valor nas despesas nem usar o ajuste do ICMS para simular essa diferença. Fiscal/despachante deve confirmar a incidência, a alocação por declaração/item e o preenchimento da Duimp/DIR; não considerar todas as despesas como componentes da base. Validar a extensão necessária ao simulador antes de liberar para casos que envolvam essas taxas.

### Serviços: conciliação de caixa e IRRF retido — divergência reproduzida, pendente de revisão

Neste teste sintético, manter os demais tributos antigos iguais a zero. A fatura é de R$ 1.000,00 brutos, com retenção de IRRF de 15% (sem gross-up). A retenção reduz o repasse ao fornecedor; não é um custo adicional à fatura bruta. A divergência já existe na versão principal e não decorre da mudança de março.

| Cenário | Remessa ao fornecedor | IRRF | CBS/IBS somados ao custo | Caixa esperado | Total atual exibido |
|---|---:|---:|---:|---:|---:|
| Sem gross-up, regime anterior / Jan–Fev | 850,00 | 150,00 | 0,00 | 1.000,00 | 1.150,00 |
| Sem gross-up, Mar–Dez | 850,00 | 150,00 | 105,00 | 1.105,00 | 1.255,00 |
| Com gross-up, R$ 1.000,00 líquidos prometidos, Jan–Fev | 1.000,00 | 176,47 | 0,00 | 1.176,47 | 1.176,47 |

Na segunda linha, os R$ 105,00 de CBS/IBS são mantidos fixos para isolar a soma de caixa, sem concluir sobre a base tributável. No gross-up, a conta de IRRF resulta de 1.000/0,85 − 1.000. Conferir os termos contratuais (preço bruto ou líquido), tributos, bases, retenções e seus respectivos responsáveis com Fiscal. Não usar o total da modalidade sem gross-up em orçamento real até corrigir e validar o cálculo. A revisão de implementação deve separar remessa, IRRF a pagar e caixa total na tela e no Excel, com regressão para ambos os modos e períodos; o caso com gross-up deve ser preservado.

## 3. Homologação técnica

- [x] Testes automatizados: 128 verificações da versão atual passaram em harness JavaScript com DOM e exportações simulados; uma versão anterior da suíte também passou em Node.js. Reexecutar `node reforma.test.cjs` na homologação. Inclui integridade das fontes no CSV, distinção de créditos e valores e nomes de arquivos de serviços por período.
- [ ] Navegador: repetir a mudança de período em cada aba; verificar rótulos, valores, gráficos e campos habilitados.
- [ ] Exportações reais: abrir o CSV fiscal e os arquivos XLSX de bens e serviços; conferir valores e links em relação à interface.
- [ ] Fiscal/GTR: conferir os casos de fronteira e de componentes adicionais da base acima, e confirmar legislação e regras de transição vigentes, incluindo exceções, antes de liberar.
- [ ] Fiscal/despachante: quando houver Duimp anonimizada de Jan–Fev/2027, confrontar separadamente CBS nominal calculada na declaração, CBS/IBS efetivamente exigíveis (zero no período) e PIS/Pasep-Importação, Cofins-Importação e IPI conforme regras aplicáveis com os campos da exportação. Não interpretar CBS calculada como desembolso; verificar apresentação do IBS na declaração.
- [ ] Serviços: resolver a divergência de soma do IRRF sem gross-up acima e validar ambos os modos na tela e no XLSX, separadamente das bases fiscais.
- [ ] Aprovação explícita de publicação. A versão principal permanece inalterada.

## 4. Referências para conferência (atualização de 31/12/2026)

- [Notícia Siscomex Importação nº 121/2026](https://www.gov.br/siscomex/pt-br/noticias/noticias-siscomex-importacao/Comunicados/importacao-no-2026-121): declarações de importação calculam CBS às alíquotas de 2027, mas operações de janeiro e fevereiro ficam sem recolhimento de CBS/IBS. PIS/Pasep-Importação, Cofins-Importação e IPI continuam sujeitos às regras vigentes nesse intervalo.

- [Notícia Siscomex Importação nº 113/2026](https://www.gov.br/siscomex/pt-br/noticias/noticias-siscomex-importacao/Comunicados/importacao-no-2026-113): novas importações não podem ser registradas via DI ou DSI a partir de 11/12/2026; isso não exclui referências a declarações legadas.

- [Ato Conjunto RFB/CGIBS nº 29/2026, arts. 2–4](https://cgibs.gov.br/upload/arquivos/202612/29230730-ato-conjunto-rfb-cgibs-29-29-12-dou.pdf): alíquota de referência CBS de 10,5%; na ausência de lei específica indicada no ato, redução de 0,1 ponto percentual, resultando em 10,4% na hipótese geral. IBS estadual e municipal de 0,05% cada. Regimes diferenciados e específicos exigem conferência. A definição de alíquotas não antecipa a cobrança para janeiro.
- [Ato Conjunto RFB/CGIBS nº 28/2026](https://cgibs.gov.br/upload/arquivos/202612/29230731-ato-conjunto-rfb-cgibs-28-29-12-dou.pdf): estende o programa de conformidade até 28/02/2027 nas condições do ato e da decisão judicial; não é dispensa geral de obrigações.
- [Cronograma oficial dos documentos fiscais eletrônicos](https://www.gov.br/receitafederal/pt-br/acesso-a-informacao/acoes-e-programas/reforma-tributaria-do-consumo/orientacoes-da-reforma-tributaria/cronograma): no cronograma atualizado, Duimp e NF-e de importação constam em 01/01/2027; algumas outras categorias constam em março. Destaque/teste, disponibilização de ambientes e recolhimento são eventos distintos.
- [Ato Conjunto RFB/CGIBS nº 19/2026, arts. 2–3](https://cgibs.gov.br/upload/arquivos/202612/22064506-ato-conjunto-rfb-cgibs-19-18-12-dou-1.pdf): componentes adicionais da base de cálculo e tratamento documental na importação.

- [Comunicado conjunto RFB/CGIBS — adiamento da reforma tributária](https://www.gov.br/fazenda/pt-br/canais_atendimento/imprensa/notas-conjuntas/comite-gestor-do-IBS-e-receita-federal-emitem-comunicado-conjunto-sobre-adiamento-da-reforma-tributaria)
- [Nota da PGFN sobre a vigência da decisão (atualizada em 28/12/2026)](https://www.gov.br/fazenda/pt-br/canais_atendimento/imprensa/notas-a-imprensa/2026/dezembro/pgfn-reafirma-seguranca-juridica-e-pleno-cumprimento-da-decisao-do-stf-sobre-o-cronograma-da-reforma-tributaria-do-consumo/)
- [LC 214/2025, art. 67 — momento de apuração em importação de bens](https://legis.senado.gov.br/norma/40180341/publicacao/40181429)
- [Resolução do Senado Federal nº 61/2026](https://legis.senado.leg.br/norma/44612226/publicacao/44616287)

Segundo a PGFN, a decisão permanece eficaz enquanto o referendo está pendente. Conferir eventual revisão plenária e atualizações oficiais na data da homologação. A taxa efetiva de CBS adotada é uma premissa geral editável, não uma regra universal por contribuinte ou produto.
