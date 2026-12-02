# Base de Conhecimento

## Dados Utilizados

A VERA utiliza 4 arquivos enxutos e interligados na pasta `data/` para auditar medições mensais de contratos com rastreabilidade e respeito às alçadas de aprovação:

| Arquivo | Formato | Utilização no Agente |
|---------|---------|----------------------|
| `projetos.json` | JSON | Identificar o projeto, o centro de custo, o orçamento mensal e o gestor responsável |
| `pessoas_alcadas.json` | JSON | Mapear cargos, e-mails e limites de aprovação (alçadas) para direcionar alertas corretamente |
| `medicoes_contratos.csv` | CSV | Base mensal de medições (simulando exportação SAP/Excel) auditada pelo motor Python |
| `tipos_erros.json` | JSON | Catálogo padronizado de regras de auditoria, severidade e ação corretiva esperada |

---

## Adaptações nos Dados

Os arquivos originais de finanças pessoais do template foram substituídos por uma base corporativa enxuta de **gestão e auditoria de contratos**.

A base `medicoes_contratos.csv` contém 8 lançamentos mensais (4 regulares e 4 com falhas reais comuns na rotina operacional: duplicidade exata, estouro acima do contratado, descrição genérica e cobrança sem lastro contratual). Isso permite validar 100% das contas manualmente em segundos e testar o comportamento anti-alucinação da IA.

---

## Estratégia de Integração

### Como os dados são carregados?
Os arquivos da pasta `data/` são carregados localmente pelo motor em Python (`pandas` e `json`) no início da execução. Antes de qualquer cálculo, o script executa travas de integridade (`assert`) para garantir que o arquivo não está vazio e possui todas as colunas obrigatórias.

### Como os dados são usados no prompt?
A tabela bruta (`medicoes_contratos.csv`) **não é enviada inteira para a LLM**.
1. O **Python** cruza as medições com `projetos.json`, `pessoas_alcadas.json` e `tipos_erros.json`, calcula todos os totais e isola apenas as linhas com desvio.
2. O resultado validado é montado em um **contexto enxuto (JSON/texto)** e enviado no prompt do usuário junto às regras de Linguagem Simples e ao roteiro DMAIC no `System Prompt`.

---

## Exemplo de Contexto Montado

```text
RESUMO VALIDADO (MOTOR PYTHON):
- Período: Novembro/2026
- Total medido no arquivo: R$ 130.100,00 (8 linhas)
- Total em risco (retido): R$ 81.600,00 (4 linhas com desvio)

DESVIOS DETECTADOS:
1. Contrato CT-104 | Projeto: PRJ-01 (Manutenção Predial Sede)
   - Fornecedor: Alfa Manutenção | Data: 2026-11-05
   - Erro: ERR-01 (Lançamento duplicado) | Valor em risco: R$ 12.000,00
   - Responsável: Ana Paula Rocha (ana.rocha@empresa.com.br) — dentro da alçada (R$ 15.000,00)

2. Contrato CT-209 | Projeto: PRJ-01 (Manutenção Predial Sede)
   - Fornecedor: Beta Engenharia | Data: 2026-11-12
   - Erro: ERR-02 (Estouro de valor: +R$ 3.400,00) + ERR-03 (Item genérico: "Serviços diversos de apoio")
   - Responsável: Ana Paula Rocha (ana.rocha@empresa.com.br)

3. Contrato CT-209 | Projeto: PRJ-01 (Manutenção Predial Sede)
   - Fornecedor: Beta Engenharia | Data: 2026-11-22
   - Erro: ERR-04 (Cobrança sem lastro contratual: R$ 3.200,00) + ERR-03 (Item genérico: "Ajuste complementar fora de escopo")
   - Responsável: Ana Paula Rocha (ana.rocha@empresa.com.br)

4. Contrato CT-401 | Projeto: PRJ-02 (Obra Subestação Sul)
   - Fornecedor: Delta Energia | Data: 2026-11-25
   - Erro: ERR-02 (Estouro de valor: +R$ 18.000,00 — medido R$ 58.000,00 vs contratado R$ 40.000,00)
   - Alerta de Alçada: excede o limite da Gestora (R$ 15.000,00). Escalar para Roberto Almeida (roberto.almeida@empresa.com.br).
