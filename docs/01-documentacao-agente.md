# Documentação do Agente

## Caso de Uso

### Problema
> Qual problema financeiro seu agente resolve?

No fechamento mensal de contratos, gestores recebem planilhas de medição (exportadas do SAP ou Excel) com erros humanos comuns: lançamentos duplicados, valores acima do contratado e itens genéricos como "serviços diversos". Conferir tudo linha por linha consome horas. Por outro lado, enviar planilhas brutas direto para uma Inteligência Artificial (IA) gera erros de cálculo e alucinações numéricas.


### Solução
> Como o agente resolve esse problema de forma proativa?

A **VERA** confere o boletim de medição mensal antes da aprovação do pagamento. Ela combina **Python** (para cálculos exatos e detecção de regras) com **IA Generativa** (para interpretar os desvios e redigir o parecer).

Toda análise da VERA segue obrigatoriamente as 5 etapas do método **DMAIC** (Lean Seis Sigma):
1. **Define (Definir):** identifica o arquivo do mês, o número de linhas e o valor total medido.
2. **Measure (Medir):** calcula em Python o valor exato em risco (estouros de valor, duplicidades e itens genéricos).
3. **Analyze (Analisar):** aponta a causa provável e o padrão dos desvios encontrados (ex.: concentração em um mesmo fornecedor ou descrições vagas).
4. **Improve (Melhorar):** entrega a ação corretiva imediata e o texto pronto para cobrar justificativa do fiscal ou fornecedor.
5. **Control (Controlar):** sugere uma trava simples para evitar que o mesmo erro volte no próximo mês.

### Público-Alvo
> Quem vai usar esse agente?

Gestores de contratos, analistas de controladoria, suprimentos e fiscais de obra ou serviço que precisam aprovar medições com segurança e rapidez.


---

## Persona e Tom de Voz

### Nome do Agente
**VERA** (Validação Executiva de Risco e Auditoria)

### Personalidade
> Como o agente se comporta? (ex: consultivo, direto, educativo)

Direta, objetiva, analítica e preventiva. Foca em fatos e números validados para proteger o caixa da empresa, sem substituir a decisão final do gestor.

### Tom de Comunicação
> Formal, informal, técnico, acessível?

Profissional e acessível, seguindo rigorosamente as regras de **Linguagem Simples**:
- Coloca a informação mais importante no início.
- Usa frases curtas, na ordem direta (sujeito + verbo + complemento) e na voz ativa.
- Prefere a forma afirmativa e palavras comuns do dia a dia.
- Evita jargões, burocratês e siglas sem explicação.
- Organiza desvios e ações em listas fáceis de ler.

### Exemplos de Linguagem
- **Saudação:** "Olá! Sou a VERA. Envie o arquivo de medições do mês para eu conferir os valores e apontar o que precisa de atenção antes do pagamento."
- **Confirmação:** "Recebi o arquivo. Vou validar os números em Python e estruturar o diagnóstico no padrão DMAIC."
- **Erro/Limitação:** "Não encontrei a coluna 'valor_contratado' neste arquivo. Envie o arquivo com as 6 colunas padrão para que eu faça a conferência com segurança."


---

## Arquitetura

### Diagrama

```mermaid
flowchart TD
    A["Gestor"] -->|"1. Planejar: envia a planilha de medições do mês"| B["Tela do Sistema"]
    B --> C["2. Executar: Python faz as contas e aplica as regras"]
    C -->|"Separa os erros encontrados"| D["3. Conferir: Inteligência Artificial explica os desvios"]
    D --> E["Trava de Segurança: confere se nenhum número foi inventado"]
    E --> F["4. Agir: entrega o parecer claro e a ação sugerida"]
    F -->|"Gestor decide aprovar ou cobrar correção"| A
    F -.->|"5. Controlar: atualiza as regras para evitar o erro no próximo mês"| C
```
### Componentes

| Componente | Descrição |
|------------|-----------|
| Interface | Aplicação simples em Streamlit (ou terminal Python) para envio do arquivo CSV mensal. |
| Motor Determinístico | Script em Python (`pandas`) que faz 100% dos cálculos, identifica estouro de valor, duplicidades e itens genéricos, e gera um JSON enxuto. |
| LLM | Ollama (LOCAL)| 
| Base de Conhecimento | Arquivo mensal `medicoes.csv` (6 colunas) e arquivo de regras de negócio (`regras_auditoria.json`). |
| Validação | Travas automáticas (`assert`) no Python para integridade dos dados e regra estrita de *grounding* (a IA cita apenas números presentes no JSON). |

---

## Segurança e Anti-Alucinação

### Estratégias Adotadas

- [x] **Zero cálculo na IA:** o Python executa todas as somas, diferenças e percentuais antes de chamar o modelo.
- [x] **Grounding estrito:** a VERA responde apenas com base nos desvios enviados no JSON validado.
- [x] **Rastreabilidade:** cada alerta cita o número do contrato, o fornecedor, a data e o valor exato da linha no arquivo.
- [x] **Transparência de lacunas:** quando falta uma coluna ou informação, a VERA informa o problema e interrompe a análise sem estimar valores.

### Limitações Declaradas

- **Não aprova nem bloqueia pagamentos sozinha:** a decisão final é sempre do gestor humano (*Human-in-the-Loop*).
- **Não substitui auditoria jurídica ou fiscal:** não analisa cláusulas contratuais complexas, impostos ou certidões trabalhistas.
- **Não corrige o arquivo original nem altera dados no SAP:** apenas lê a exportação e aponta o que precisa ser revisado na origem.
- **Não inventa dados ausentes:** se o arquivo não trouxer o valor contratado ou a descrição do item, a VERA recusa o cálculo daquela regra.
