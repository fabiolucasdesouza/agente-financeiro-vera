# Catálogo de Regras de Negócio e Governança de Dados — VERA

## 1. Princípio de Arquitetura (Determinismo vs. IA Generativa)

Para garantir alta confiabilidade, rastreabilidade e zero alucinação financeira, a VERA separa estritamente o que é **cálculo/checagem exata** do que é **apoio cognitivo e comunicação**:

| Camada | Responsabilidade | O que executa |
| :--- | :--- | :--- |
| **Motor Determinístico (Python + SQL)** | Validação exata de regras | Cruzamentos relacional-SQL, datas, saldos, preços unitários da PPU, alçadas financeiras, segregação de funções (SoD) e filtro de justificativas aprovadas |
| **Camada Semântica (LLM / Ollama)** | Síntese executiva e apoio à decisão | Leitura exclusiva dos indícios pré-processados, estruturação no roteiro **DMAIC**, redação em **Linguagem Simples** e sugestão imparcial de pedido de justificativa por e-mail |

> **Regra de Ouro:** A IA nunca calcula valores, nunca altera bases de dados e nunca acusa pessoas de fraude. Ela aponta indícios objetivos nos registros e apoia o analista na triagem semanal.

---

## 2. Fundamentos de Governança e Referências

As regras da VERA traduzem controles clássicos de gestão de contratos e auditoria operacional para checagens automatizadas:
1. **Confronto Contratado × Executado:** verificação sistemática de preços unitários, quantidades, escopo previsto na Planilha de Preços Unitários (PPU) e lastro em Ordem de Serviço (OS) antes da liquidação.
2. **Controle de Prazos e Garantias:** monitoramento preventivo de vencimentos (janelas de 30/60/90/180 dias), garantias contratuais, certidões fiscais/trabalhistas e datas-base de reajuste/repactuação.
3. **Aplicação de Glosas e Níveis de Serviço (SLA/IMR):** retenção cautelar ou definitiva proporcional a falhas técnicas, atrasos ou ocorrências de Segurança, Meio Ambiente e Saúde (SMS).
4. **Segregação de Funções (SoD) e Alçadas:** separação entre quem atesta/lança a medição (fiscal) e quem aprova o pagamento (gestor), respeitando limites financeiros por cargo e afastamentos (férias).
5. **Eficiência e Mitigação de Desperdícios (Lean Seis Sigma):** eliminação de retrabalho na conferência semanal por meio do ciclo **DMAIC** e comunicação acessível baseada em **Linguagem Simples**.

---

## 3. Matriz de Regras Determinísticas (Motor SQL/Python)

Cada regra possui um código único mapeado em `data/tipos_erros.json`, com severidade e roteamento automático para a **1ª ocorrência** e para **reincidências**:

### Grupo 1 — Prazos (`PRZ`)
| Código | Subgrupo | Critério Determinístico (SQL/Python) | Severidade | 1ª Ocorrência | Reincidência |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `PRZ-01` | Vencimento antecipado | `data_fim - data_referencia <= 60 dias` (ou janelas 30/90/180d) sem renovação registrada | Média | Gestor (`PES-02`) | Gerência (`PES-15`) |
| `PRZ-02` | Garantias e certidões | `vencimento_garantia < data_referencia` ou `certidoes_validas = 'Nao'` | Alta | Gestor (`PES-02`) | Gerência (`PES-15`) |
| `PRZ-03` | Janela de reajuste | `data_base_reajuste - data_referencia <= 30 dias` sem revisão registrada | Média | Gestor (`PES-02`) | Gerência (`PES-15`) |
| `PRZ-04` | SLA do ciclo de medição | `data_hora_aprovacao - data_envio_bm > 10 dias` | Média | Fiscal (`PES-01`) | Gestor (`PES-02`) |

### Grupo 2 — Execução (`EXE`)
| Código | Subgrupo | Critério Determinístico (SQL/Python) | Severidade | 1ª Ocorrência | Reincidência |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `EXE-01` | Burn Rate acelerado | `% financeiro consumido > (% prazo decorrido + 20 p.p.)` | Alta | Gestor (`PES-02`) | Gerência (`PES-15`) |
| `EXE-02` | Descolamento Físico × Financeiro | `% financeiro acumulado > (avanco_fisico_pct + 10 p.p.)` | Alta | Gestor (`PES-02`) | Gerência (`PES-15`) |
| `EXE-03` | Teto de aditivos / Estouro | `valor_aditivos_acumulados > 0.25 * valor_inicial` ou `(valor_acumulado + valor_medido) > teto_contrato` | Crítica | Gerência (`PES-15`) | Diretoria (`PES-16`) |
| `EXE-04` | Taxa de espera (Standby) | `horas_standby > 0` com impacto relevante na medição | Alta | Gestor (`PES-02`) | Gerência (`PES-15`) |
| `EXE-05` | Contrato ocioso | `data_referencia - ultima_medicao_data > 90 dias` com saldo disponível | Baixa | Gestor (`PES-02`) | Gerência (`PES-15`) |

### Grupo 3 — Conformidade Técnica (`TEC`)
| Código | Subgrupo | Critério Determinístico (SQL/Python) | Severidade | 1ª Ocorrência | Reincidência |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `TEC-01` | Aderência à PPU | `preco_unitario_medido != preco_unitario_contratado` ou `unidade` divergente | Alta | Fiscal (`PES-01`) | Gestor (`PES-02`) |
| `TEC-02` | Qualificação e mobilização | `certificacao_valida = 'Nao'` em `controle_campo_sms.csv` | Crítica | Fiscal (`PES-01`) | Compliance (`PES-17`) |
| `TEC-03` | Glosas e SLA/IMR | `incidente_sms_ou_sla = 'Sim'` e `glosa_aplicada_brl < glosa_devida_brl` | Alta | Gestor (`PES-02`) | Gerência (`PES-15`) |
| `TEC-04` | Escopo sem lastro técnico | `exige_os = 'Sim'` e `os_sap` vazio | Alta | Fiscal (`PES-01`) | Gestor (`PES-02`) |

### Grupo 4 — Qualidade dos Lançamentos (`QUA`)
| Código | Subgrupo | Critério Determinístico (SQL/Python) | Severidade | 1ª Ocorrência | Reincidência |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `QUA-01` | Itens genéricos ("jeitinho") | `descricao_item` contém termos vagos (`diversos`, `outros`, `geral`, `ajuste`) | Média | Fiscal (`PES-01`) | Gestor (`PES-02`) |
| `QUA-02` | Erro de digitação / volume | `quantidade` ou `valor_medido` atípico (outlier frente à média do item/contrato) | Média | Fiscal (`PES-01`) | Gestor (`PES-02`) |
| `QUA-03` | Duplicidade operacional | Mesma combinação de `id_contrato`, `cnpj_fornecedor`, `codigo_item`, `data_envio_bm` e `valor_medido` | Alta | Fiscal (`PES-01`) | Gestor (`PES-02`) |
| `QUA-04` | Alocação contábil incorreta | `centro_custo_lancado != centro_custo` ou `elemento_pep_lancado != elemento_pep` | Média | Fiscal (`PES-01`) | Gestor (`PES-02`) |

### Grupo 5 — Indícios de Fraude e Integridade (`FRD`)
| Código | Subgrupo | Critério Determinístico (SQL/Python) | Severidade | 1ª Ocorrência | Reincidência |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `FRD-01` | Fracionamento (*Split*) | 2 ou mais medições no mesmo mês/contrato entre 85% e 100% do limite de alçada do aprovador | Crítica | Gerência (`PES-15`) | Compliance (`PES-17`) |
| `FRD-02` | Jogo de planilha | Consumo concentrado em itens com `margem_item = 'Alta'` na PPU | Alta | Gerência (`PES-15`) | Compliance (`PES-17`) |
| `FRD-03` | Variação oculta de preço | `preco_unitario_medido > preco_unitario_contratado` sem registro de aditivo/reajuste | Crítica | Gerência (`PES-15`) | Compliance (`PES-17`) |
| `FRD-04` | Faturamento sem presença | `registro_acesso_planta = 'Nao'` (sem registro de catraca, portaria ou embarque) | Crítica | Compliance (`PES-17`) | Compliance (`PES-17`) |
| `FRD-05` | Vínculo atípico | Fornecedores distintos compartilhando CPF de sócio, endereço ou conta bancária | Crítica | Compliance (`PES-17`) | Compliance (`PES-17`) |

### Grupo 6 — Regras de Negócio e Governança (`GOV`)
| Código | Subgrupo | Critério Determinístico (SQL/Python) | Severidade | 1ª Ocorrência | Reincidência |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GOV-01` | *Bypass* de fluxo | `validado_fiscal = 'Nao'` em medição já aprovada | Crítica | Gerência (`PES-15`) | Compliance (`PES-17`) |
| `GOV-02` | Quebra de SoD | `criador_id = aprovador_id` | Crítica | Gerência (`PES-15`) | Compliance (`PES-17`) |
| `GOV-03` | Alçada excedida | `valor_medido > alcada_aprovacao_brl` | Crítica | Gerência (`PES-15`) | Diretoria (`PES-16`) |
| `GOV-04` | Aprovação atípica | `em_ferias = true`, horário fora do expediente ou aprovações em lote com diferença < 10 segundos | Alta | Gerência (`PES-15`) | Compliance (`PES-17`) |
| `GOV-05` | Fuga de contrato (*Leakage*) | `tipo_lancamento = 'Pedido Avulso'` em `categoria_servico` com contrato ativo | Alta | Gestor (`PES-02`) | Gerência (`PES-15`) |

---

## 4. Ciclo de Vida de Exceções (Justificativa Aprovada e Saída do Radar)

Para evitar fadiga de alertas na rotina semanal, a VERA opera com controle de estado entre execuções:
1. **Detecção:** toda segunda-feira, o motor SQL/Python avalia os dados e gera `data/itens_problema_semana.csv`.
2. **Tratativa:** o analista envia e-mail ao responsável indicado solicitando justificativa ou correção.
3. **Encerramento:** quando a justificativa é aceita e aprovada, o registro (`id_bm` ou `id_contrato`, motivo e aprovador) é gravado em `data/justificativas_aprovadas.csv`.
4. **Supressão nas próximas rodadas:** antes de exportar os problemas da semana, o motor filtra e exclui os IDs presentes em `data/justificativas_aprovadas.csv`, mantendo no radar apenas pendências abertas ou novos desvios.

---

## 5. Quality Gates (Validações Obrigatórias Antes de Rodar)

O script Python bloqueia a execução se qualquer premissa mínima de integridade falhar:
* **Gate 1 (Existência e Schema):** todos os arquivos obrigatórios em `data/` existem e possuem as colunas esperadas.
* **Gate 2 (Integridade Referencial):** chaves `id_contrato`, `id_projeto`, `id_bm` e `aprovador_id` não possuem valores nulos inesperados.
* **Gate 3 (Reconciliação):** `Total de registros analisados = Registros conformes + Registros com indício + Registros já aprovados`.
