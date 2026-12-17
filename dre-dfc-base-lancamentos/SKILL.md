---
name: "dre-dfc-base-lancamentos"
description: "Recebe todos os extratos e as vendas de um cliente e monta base única de lançamentos, DRE gerencial, DFC e frentes de análise (antecipação, capital de giro, repasses, serviços, leads) no padrão Axio."
---

# DRE, DFC e base de lançamentos (padrão Axio)

Responder sempre em português (Brasil). Entrega padrão: um .xlsx com as abas abaixo, tudo por fórmula a partir de UMA base de lançamentos, mais as frentes de análise da seção 8.

## 0. Fluxo: a pessoa joga os arquivos, a skill monta tudo

### 0.1 Pedir (checklist de entrada)
Antes de calcular, listar o que chegou e pedir o que falta, de uma vez só:
- **Extratos de TODAS as contas** (todas as contas e bancos, todos os meses do período), em PDF, OFX, CSV ou XLSX.
- **Maquininhas/adquirentes** (Cielo, Stone, Rede, PagSeguro, Mercado Pago...): relatório de **vendas** (data, bandeira, débito/crédito, parcelas, valor bruto, taxa, líquido) e de **recebíveis** (data prevista e paga).
- **Números de venda** do sistema de gestão (ex.: Clinicorp, ERP, PDV): faturamento por mês e, se houver, por serviço/produto, por profissional e por cliente; formas de pagamento; cancelamentos.
- Opcional: planilha de leads/CRM, folha/contratos de profissionais, contratos de empréstimo, notas de compra de insumos.
- Contexto: período, regime tributário, quem são os sócios, profissionais e regras de repasse/comissão.

### 0.2 Extrair e padronizar
1. Para cada arquivo, extrair as linhas para a base com Data, Conta/origem, Fonte, Descrição original, Contraparte e Valor. PDF de texto: pdftotext -layout; PDF escaneado: ler as páginas como imagem; nunca "chutar" valores.
2. Conferir **saldo inicial + movimentos = saldo final** de cada extrato e mês; reportar qualquer diferença.
3. **Deduplicar**: a mesma operação pode aparecer em dois extratos (transferência entre contas próprias, recebível da maquininha que cai no banco). Transferências entre contas próprias = "anulam".
4. Vendas no cartão: base de vendas da adquirente com taxa real por venda; recebimentos no banco não viram receita de novo ("Fora da DRE").
5. Receita da DRE = números de venda do sistema por competência; conciliar com o que entrou no caixa (diferença = prazos, cancelamentos, dinheiro em espécie não depositado).

### 0.3 Classificar
1. Pré-classificar cada linha por regras (contraparte, palavras-chave, valor recorrente) nas contas DRE e grupos DFC das seções 2 e 3.
2. O que não for óbvio fica "(a classificar)", em amarelo, com sugestão na coluna de observação.
3. Entregar ao usuário a lista de dúvidas agrupada por contraparte (quem, quanto, quantas vezes, sugestão) e aplicar as respostas em lote.
4. Recebimentos em dinheiro de vendas sem depósito = "Ficou em espécie" (saída não operacional), para fechar caixa × vendas.

### 0.4 Montar e conferir
Montar Lançamentos → DRE gerencial → DRE trimestral → DFC → DFC trimestral → Painel–conferência, rodar as checagens da seção 7 e só então as frentes da seção 8.

## 1. Premissas de conceito (não negociáveis)
1. **DRE = competência; DFC = caixa.** Receita na DRE vem do sistema de vendas (ex.: Clinicorp) pela data da venda; na DFC entra o dinheiro quando cai no banco/maquininha.
2. **Uma única base de lançamentos.** Toda linha da DRE e da DFC é SUMIFS dessa base. Nada digitado direto nas demonstrações.
3. **Cada lançamento tem duas classificações:** Conta DRE e Grupo DFC. Elas precisam ser coerentes (ex.: Conta DRE "Retiradas da sócia" → Grupo DFC "Retiradas/aportes do sócio"; folha e repasses → "Pagamentos a pessoas físicas"). Revisar incoerências sempre que o usuário reclassificar.
4. **Recebimentos que já estão nas vendas** (Pix, cartão, dinheiro de clientes) vão como "Fora da DRE (já contado nas vendas)" — entram só na DFC, para não contar receita duas vezes.
5. **Entrada e saída que se anulam** (transferência entre contas próprias, estorno e devolução do mesmo valor) = "Fora da DRE e do caixa".
6. **Taxas de cartão = despesa de vendas** (MDR + antecipação embutida). Não vão para despesas financeiras.
7. **Despesas financeiras** = só empréstimos: entradas e pagamentos (parcelas e juros), em bloco próprio abaixo do resultado operacional, fora das despesas operacionais.
8. **Devoluções/reembolsos a clientes** ficam em "Impostos, devoluções e deduções", dentro da dedução da receita.
9. **Retirada do sócio fica fora da DRE operacional**: aparece como "Distribuição de lucros" depois do resultado. Pró-labore fixo só entra como premissa de caixa se o usuário pedir.
10. **Investimentos** (máquinas e equipamentos, obras e benfeitorias, treinamentos/mentorias) ficam em bloco próprio, abaixo do resultado operacional, não em despesas.
11. **Receitas não operacionais** (ex.: sublocação de salas) em bloco próprio.
12. **Custo do serviço** separa insumos/medicamentos de repasses a profissionais por atendimento. Folha da equipe fixa fica em despesas com pessoal.
13. **Comissões** pagas no mês seguinte entram no mês do pagamento na DFC e no mês de competência na DRE.
14. **Sem linhas "a classificar" na versão final.** Enquanto houver dúvidas, usar linhas "(a classificar)" e listar as dúvidas para o usuário; remover quando ele validar.
15. **Estimativas** (ex.: taxa de cartão sem extrato) são marcadas como estimativa e calculadas em aba própria.

## 2. Estrutura da DRE gerencial
- Cada mês tem **duas colunas: valor e % ROB** (valor da linha ÷ receita bruta do mês). Total e % ROB do total no fim.
- Grupos em **negrito/MAIÚSCULAS** com SUM das linhas de detalhe; detalhes começam com **"*"** (o SUMIFS usa SUBSTITUTE($A;"*";"")). Linha em branco entre grupos. Linhas de % (margens) logo abaixo dos resultados.
- Ordem:
  1. RECEITA BRUTA (por linha de serviço)
  2. IMPOSTOS, DEVOLUÇÕES E DEDUÇÕES (* Simples/DAS, * Devolução e reembolso) → IMPOSTOS/ROB %
  3. RECEITA LÍQUIDA → ROL/ROB %
  4. CUSTO DOS SERVIÇOS (CMV) (* Insumos, medicamentos e manipulação; * Repasses a profissionais) → CMV/ROL %
  5. RESULTADO BRUTO → MARGEM BRUTA %
  6. DESPESAS OPERACIONAIS = Comerciais (taxas de cartão, comissões) + Administrativas + Marketing + Pessoal (folha) → DESPESAS/ROL %
  7. RESULTADO OPERACIONAL → MARGEM OPERACIONAL %
  8. DESPESAS FINANCEIRAS (* Entradas de empréstimos; * Pagamentos de empréstimos)
  9. RECEITAS NÃO OPERACIONAIS
  10. INVESTIMENTOS
  11. RESULTADO APÓS NÃO OPERACIONAIS E INVESTIMENTOS (resultado líquido)
  12. DISTRIBUIÇÃO DE LUCRO (retiradas)
  13. RESULTADO APÓS DISTRIBUIÇÃO (sobra)
- **DRE trimestral**: mesma estrutura, células = soma explícita das colunas mensais da gerencial (nunca SUM em faixa que inclua colunas de %).

## 3. Estrutura da DFC
- Cada mês com valor e **% EO** (% das entradas operacionais do mês).
- ATIVIDADES OPERACIONAIS: entradas (cartão por adquirente, Pix/TED/boleto, dinheiro) → Total de entradas; saídas (insumos, pessoas físicas, empresas, impostos, energia, tarifas, comissões, devoluções) → Total de saídas → CAIXA GERADO PELA OPERAÇÃO.
- ATIVIDADES NÃO OPERACIONAIS: entradas (aportes, transferências recebidas, sublocação) e saídas (retiradas pelo banco, dinheiro que ficou em espécie, transferências enviadas) → RESULTADO NÃO OPERACIONAL.
- ATIVIDADES DE FINANCIAMENTO (empréstimos) → RESULTADO FINANCEIRO.
- VARIAÇÃO DE CAIXA REGISTRADA e saldo acumulado.
- Bloco **Indicadores de caixa**: insumos pagos/entradas (CMV de caixa), pessoas físicas/entradas, impostos/entradas, saídas/entradas, margem de caixa operacional, retiradas/caixa da operação, variação/entradas, entradas/receita bruta da DRE, caixa da operação/resultado operacional da DRE.

## 4. Modelo da base de lançamentos (aba "Lançamentos")
Colunas, nesta ordem:
| Col | Campo | Regra |
|---|---|---|
| A | Data | data do extrato |
| B | Mês | texto "jan/26" (chave dos SUMIFS) |
| C | Conta/origem | banco ou adquirente |
| D | Fonte | tipo de documento (extrato, vendas Cielo, Clinicorp...) |
| E | Descrição | texto original do extrato |
| F | Contraparte | quem pagou/recebeu |
| G | Valor DRE | negativo = saída |
| H | Entrada/Saída | fórmula pelo sinal (ou "Anulam") — sempre à ESQUERDA da Conta DRE |
| I | Conta DRE | lista suspensa; nomes IDÊNTICOS aos da DRE (sem "*") |
| J | Valor DFC | valor que mexe no caixa |
| K | Grupo DFC | lista suspensa; nomes idênticos aos da DFC |
| L | Sugestão/obs. | dúvida ou justificativa |
- Listas suspensas vêm de uma aba oculta "Opções da lista suspensa" (coluna A = contas DRE, B = grupos DFC). Ao criar conta nova, atualizar a lista E o intervalo da validação.
- Linhas com dúvida em amarelo, com observação do que pode ser.
- Regras de classificação recorrentes: supermercado/padaria/mercantil → Copa (despesa adm.); cancelamento com devolução → Devolução e reembolso; Pix a profissional por atendimento → Repasses; estagiário/funcionário → Folha.

## 5. Abas de apoio
- **Painel – conferência**: cada número de dashboard reproduzido por fórmula para o usuário validar.
- **Receita por serviço / Procedimentos**: quantidade = procedimentos lançados (não pacientes); chamar de "valor médio por procedimento", não ticket.
- **Notas**: fontes, datas de leitura e premissas.

## 6. Como construir (técnico)
- Editar .xlsx com LibreOffice headless via UNO (soffice na porta 2002). Fórmulas UNO: separador ";", referência `$'Aba'.A1`, funções em inglês, decimais com ponto.
- openpyxl só para LER (data_only); gravar com ele apaga as listas suspensas.
- Inserir/remover linhas pela API (Rows.insertByIndex/removeByIndex) e, antes de apagar linha referenciada, reescrever a fórmula que a usa.
- Totais de meses = soma explícita das colunas de valor (B+D+F...), nunca SUM em faixa com colunas de %.

## 8. Frentes de análise (rodar quando os dados permitirem)
Cada frente vira uma aba própria na planilha (com premissas no topo e totais/acumulado) e, se pedido, uma pasta no painel. Toda tabela traz valor em relação a algo (% da receita, % da margem, % das entradas) e uma coluna de total/acumulado logo após o rótulo.
1. **Taxas de cartão e antecipação**: a partir das vendas da adquirente, separar taxa normal (MDR) do custo de antecipação; simular três modelos lado a lado: atual (tudo antecipado), botão "só o necessário" (antecipa só o que falta para o caixa do mês não ficar negativo, puxando as parcelas mais próximas) e sem antecipar. Mostrar pago à adquirente, % da receita do cartão, % da receita bruta e % da margem.
2. **Capital de giro**: projeção pela média dos últimos meses (vendas no cartão com o mesmo mix de parcelas + resto do caixa), montada por partes: custos variáveis + despesas fixas + pró-labore − entradas fora do cartão = quanto o cartão precisa cobrir. Entregar capital necessário para parar de antecipar, mês de saída do ciclo e vendas mínimas no cartão. Pró-labore fixo do sócio entra só no caixa, como premissa, salvo pedido contrário.
3. **Pessoal e repasses**: mapa por contraparte (pagamentos, total, onde está na DRE, proposta: custo do serviço × folha × despesa) e o que falta para custear por procedimento.
4. **Receita por serviço**: por linha de serviço e por item, com quantidade de procedimentos lançados e valor médio por procedimento; ticket por cliente só com dados de cliente por linha.
5. **Leads e funil**: base linha a linha (arquivo, célula original, texto original, marcação, classificação, regra aplicada) e base por pessoa; funil por canal citado, sozinho × combinado, % de conversão e motivos de perda. Deixar explícita a regra usada para "agendou".
6. **Sublocação, empréstimos e retiradas**: identificar e separar em seus blocos; listar dúvidas (quem aluga, qual Pix foi empréstimo).
7. **Painel (dashboard)**: HTML com abas para leigos (Visão geral, Visão gerencial, Visão de caixa, Comparativo gerencial × caixa, Impacto do adiantamento, Indicadores comerciais, Base de lançamentos com filtros e CSV); gráficos com valores e %; nada de "destaques" opinativos gerados por IA. Fazer versão para o cliente sem as simulações ainda não validadas.

## 7. Checagens antes de entregar
1. Nenhum #REF!/#VALUE!/#NAME? em DRE, DFC, trimestrais e conferência.
2. Receita bruta = total do sistema de vendas (diferença explicada).
3. Resultado líquido = operacional + financeiro + não operacional + investimentos; sobra = líquido + distribuição.
4. Trimestral = gerencial (totais iguais).
5. Variação de caixa da DFC = soma dos blocos; conferir com saldo de extrato quando houver.
6. Toda Conta DRE e Grupo DFC usados existem nas listas e nas demonstrações; nenhuma linha "a classificar" sobrando.
7. Coerência Conta DRE × Grupo DFC (listar e corrigir as divergentes).
8. Informar ao usuário os números-chave que mudaram e as dúvidas em aberto.
