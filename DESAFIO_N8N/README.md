# Automação de Prospecção e Triagem Comercial B2B (n8n)

Workflow desenvolvido no **n8n** para automatizar a coleta de dados em campo e a triagem comercial de pequenos comércios locais (Águas Claras / Viamão - RS), resolvendo um gargalo real de prospecção B2B para serviços de automação e presença digital.

---

## 🎯 Problema Resolvido

Durante visitas presenciais de pesquisa de mercado em comércios locais, as anotações manuais em caderno ou blocos de notas geravam perda de contexto, falta de registro padronizado de data/hora e demora na identificação de clientes com urgência imediata.

Este fluxo transforma o celular do consultor em um terminal de captação inteligente: assim que o formulário é preenchido ao final da conversa com o lojista, o sistema padroniza os dados e classifica automaticamente a prioridade de atendimento.

---

## 🏗️ Arquitetura e Funcionamento (Nó a Nó)

O fluxo é composto por **4 etapas principais** conectadas em sequência e ramificação condicional:

### 1. Gatilho (`n8n Form Trigger`)
* **Tipo:** Nó de Gatilho (Trigger).
* **Função:** Disponibiliza um formulário web responsivo em produção (`Production URL`) para preenchimento rápido via smartphone durante ou logo após a visita comercial.
* **Campos capturados:**
  * `comercio` (Nome do estabelecimento)
  * `contato` (Nome/WhatsApp do responsável)
  * `Canal de Entrada` (WhatsApp, Instagram, Presencial, etc.)
  * `Tarefa Repetitiva` (Principal atividade manual relatada)
  * `Gargalo no pico` (Onde o atendimento trava nos horários de maior movimento)
  * `Botao magico` (Solução ideal desejada pelo comerciante)
  * `Nivel de Dor` (Classificação de urgência: *Alta*, *Média* ou *Baixa*)

### 2. Transformação de Dados (`Edit Fields / Set`)
* **Tipo:** Nó de Transformação.
* **Função:** Enriquece o pacote JSON recebido do formulário antes da tomada de decisão, garantindo rastreabilidade temporal sem exigir preenchimento manual.
* **Operação realizada:**
  * Cria o campo `data_visita` convertendo a variável de sistema `$now` do servidor para o fuso horário brasileiro (`America/Sao_Paulo`) no formato `dd/MM/yyyy HH:mm` via expressão Luxon:
    ```javascript
    {{ $now.setZone('America/Sao_Paulo').toFormat('dd/MM/yyyy HH:mm') }}
    ```
  * Mantém todos os campos originais do formulário ativos através da opção **Include Other Input Fields**.

### 3. Lógica Condicional (`IF`)
* **Tipo:** Nó de Controle de Fluxo (Decisão).
* **Função:** Avalia dinamicamente o campo `Nivel de Dor` utilizando a operação `String -> contains` (com *Ignore Case* ativado) buscando pelo termo `"Alta"`.
* **Ramificação:**
  * **Saída `true`:** Leads com dor **Alta** (necessidade imediata de solução).
  * **Saída `false`:** Leads com dor **Média** ou **Baixa** (oportunidades para nutrição e acompanhamento).

### 4. Ações Finais (`Edit Fields` — Caminhos `true` e `false`)
* **Tipo:** Nós de Saída / Classificação Final.
* **Função:** Atribuem a diretriz operacional (`acao_recomendada`) específica para cada perfil de cliente:
  * **Caminho `true` (Prioritário):** Define `URGENTE - Enviar proposta em ate 24h`.
  * **Caminho `false` (Padrão):** Define `PADRAO - Agendar follow-up da semana`.

---

## 🧪 Evidências de Teste e Execução

O workflow foi publicado em ambiente de produção e validado com submissões reais cobrindo as duas ramificações lógicas:
1. **Teste Caminho `true`:** Submissão com `Nivel de Dor = Alta`, confirmando o roteamento superior e a marcação de prioridade urgente.
2. **Teste Caminho `false`:** Submissão com `Nivel de Dor = Media`, confirmando o desvio automático para a fila de follow-up padrão.

*(Os registros detalhados de execução e os prints do fluxo em funcionamento encontram-se na pasta `/prints` deste repositório).*

---

## 📂 Estrutura do Repositório

* `workflow_prospeccao_comercios.json` — Arquivo exportado diretamente do n8n pronto para importação.
* `prints/` — Capturas de tela do fluxo ativo e das execuções validadas na aba *Executions*.
* `README.md` — Documentação técnica e funcional do projeto.
