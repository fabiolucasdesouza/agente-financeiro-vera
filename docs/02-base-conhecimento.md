# Base de Conhecimento

## Dados Utilizados

A VERA consulta 8 bases estruturadas na pasta `data/` para auditar contratos e boletins de medição mensais no setor de Óleo e Gás (cobrindo Serviços, Manutenção, Armazém, Compras, Laboratório, Navio e Plataforma):

| Arquivo | Formato | Utilização no Agente |
|---------|---------|----------------------|
| `contratos.csv` | CSV | Cadastro mestre dos 7 contratos (prazos, garantias, certidões, reajuste, saldos, aditivos e avanço físico) |
| `pessoas_alcadas.json` | JSON | Cadastro de 17 responsáveis (fiscais, gestores, gerência, diretoria e compliance), alçadas financeiras, permissões de criação/aprovação e status de férias |
| `projetos.json` | JSON | Cadastro dos 7 projetos com setor, centro de custo oficial, elemento PEP, orçamento mensal e gestor responsável |
| `fornecedores.json` | JSON | Cadastro de 8 fornecedores (CNPJ, razão social, sócios, endereço e conta bancária) para checagem de vínculo atípico e fuga de contrato |
| `tipos_erros.json` | JSON | Matriz padronizada de 27 regras de auditoria divididas em 6 grupos, com severidade e roteamento de aviso (1ª vez e reincidência) |
| `ppu_itens.csv` | CSV | Planilha de Preços Unitários (11 itens) com unidade de medida, preço contratado e classificação de margem (`Alta` ou `Normal`) |
| `controle_campo_sms.csv` | CSV | Registros operacionais de campo (12 apontamentos) com validação de certificações (NRs, CBSP/HUET), acesso físico (catraca/embarque) e glosas devidas |
| `medicoes_contratos.csv` | CSV | Boletins de medição do mês (10 lançamentos) auditados pelo motor Python para cálculo de KPIs e detecção de desvios |

---

## Adaptações nos Dados

Os arquivos originais de finanças pessoais do template foram substituídos por uma base corporativa de **auditoria contratual em Óleo e Gás**.

Para garantir validação fácil e transparente, a base `medicoes_contratos.csv` traz **10 lançamentos** (1 linha saudável de controle e 9 linhas com cenários reais plantados) que cobrem os **6 grupos de análise**:
1. **Prazos (`PRZ`):** vencimento próximo, garantia/certidão vencida, janela de reajuste e atraso no ciclo BM → FRS → NF.
2. **Execução (`EXE`):** *Burn Rate* acelerado, descolamento físico × financeiro, teto de aditivos (> 25%), excesso de *standby* e contrato ocioso (> 90 dias).
3. **Conformidade Técnica (`TEC`):** divergência na PPU, recurso sem certificação válida, glosa de SMS/SLA não aplicada e medição sem Ordem de Serviço (OS SAP).
4. **Qualidade dos Lançamentos (`QUA`):** descrição genérica ("jeitinho"), erro de digitação em quantidade, duplicidade operacional e alocação contábil incorreta (centro de custo/PEP).
5. **Fraude (`FRD`):** fracionamento (*split*) abaixo da alçada, jogo de planilha, variação oculta de preço unitário, faturamento sem registro de acesso/embarque e vínculo societário/bancário entre fornecedores.
6. **Regras de Negócio e Governança (`GOV`):** *bypass* de fluxo (aprovação sem fiscal), quebra de Segregação de Funções (SoD), alçada excedida, aprovação em férias/lote rápido e fuga de contrato (*Contract Leakage*).

---

## Estratégia de Integração

### Como os dados são carregados?
O script Python carrega os 4 arquivos CSV (`pandas`) e os 4 arquivos JSON (`json`) da pasta `data/` no início da execução. Antes de processar qualquer regra, o código roda validações de integridade (`assert`) para confirmar que as bases não estão vazias e contêm as chaves de cruzamento (`id_contrato`, `id_projeto`, `id_bm`, `cnpj_fornecedor`, `codigo_item`).

### Como os dados são usados no prompt?
As tabelas completas **não são enviadas para a IA Generativa**.
1. O **motor Python** cruza as 8 bases, calcula os KPIs de eficiência do mês (Lead Time médio, Conformidade de Primeira, Valor em Risco, Execução Financeira e Reincidência) e filtra apenas as ocorrências fora do padrão.
2. Esse diagnóstico validado é estruturado em um **JSON enxuto** e enviado no prompt do usuário, enquanto o `System Prompt` define o formato obrigatório **DMAIC** e as regras de **Linguagem Simples**.

---

## Exemplo de Contexto Montado

```text
RESUMO VALIDADO (MOTOR PYTHON - COMPETÊNCIA 2026-11):
- Contratos auditados: 7 | Medições analisadas: 10 (Total medido: R$ 525.300,00)
- Medições conformes (First Pass Yield): 1 de 10 (10,0%)
- Medições com desvio (retidas): 9 de 10 (Total em risco: R$ 510.300,00)
- Lead Time médio de aprovação: 5,2 dias

EXCEÇÕES PRIORITÁRIAS DETECTADAS:
1. [BM-009 / BM-010 | CT-107 - Offshore / Plataforma]
   - Erros: TEC-01 / FRD-03 (Preço unitário R$ 450,00 vs PPU R$ 320,00), FRD-04 (Recurso REC-109 sem registro de embarque), QUA-02 / EXE-03 (Quantidade 1.000 HH estoura saldo do contrato em R$ 10.000,00)
   - Escalonamento: 1ª vez -> Roberto Almeida (roberto.almeida@empresa.com.br) | Reincidência/Fraude -> Comitê de Compliance (compliance@empresa.com.br)

2. [BM-008 | CT-106 - Operações Marítimas / Navio]
   - Erros: EXE-04 (120h de standby = R$ 114.000,00), TEC-02 (Certificação inválida REC-108), GOV-03 (Valor acima da alçada de R$ 80.000,00), GOV-04 (Aprovado por Beatriz Vasconcelos em férias às 22h45)
   - Escalonamento: Roberto Almeida (roberto.almeida@empresa.com.br) e Comitê de Compliance (compliance@empresa.com.br)

3. [BM-005 | SEM-CONTRATO - Manutenção Industrial]
   - Erros: GOV-05 (Pedido avulso de R$ 28.000,00 com contrato ativo CT-102 na categoria) e FRD-05 (Vértice Apoio Técnico compartilha sócio, endereço e conta bancária com Beta Engenharia)
   - Escalonamento: Comitê de Compliance (compliance@empresa.com.br)
