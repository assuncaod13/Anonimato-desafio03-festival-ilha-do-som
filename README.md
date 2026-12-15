# 🎶 Desafio 03 – Festival Ilha do Som | Squad Anonimato

Análise de dados operacionais e relatos do público do **Festival Ilha do Som**, cruzando informações de vendas e feedbacks para identificar gargalos e propor melhorias estratégicas para a diretoria.

---

## 👥 1. Squad: Anonimato

| Integrante | Trilha | Responsabilidade Principal no Projeto |
| :--- | :--- | :--- |
| **Cassio Rezende Rodrigues Batista** | Ciência de Dados | Limpeza e tratamento da base de dados de vendas (`Vendas`). |
| **JADIEL TEIXEIRA ASSUNCAO** | Ciência de Dados | Revisão geral, documentação (`README.md`) e entrega final no GitHub. |
| **João Francisco de Moraes Junior** | Ciência de Dados | Geração e visualização dos mapas de calor (Vendas e Relatos). |
| **Guilherme de Pádua Ferreira Amorim** | Automação e AI | Coleta automatizada dos relatos do site (`Relatos`) e apoio no cruzamento. |
| **Ana Luiza Castro dos Santos** | Ciência de Dados | Cruzamento dos dados (`Cruzamento`) e conferência de métricas. |
| **RAFAEL NOGUEIRA DA LUZ** | Ciência de Dados | Diagnóstico do ponto crítico, respostas analíticas e recomendações na aba `Resumo`. |

---

## 🛠️ 2. Ferramenta Usada

* **Google Sheets** (e integração via Automação para captura de relatos e envio de e-mail).

---

## 🔗 3. Link da Planilha do Squad

* **Planilha:** [Planilha Equipe ANONIMATO – Desafio 03 (Festival Ilha do Som)](INSIRA_AQUI_O_LINK_DA_PLANILHA_COMO_LEITOR)
  > *(Certifique-se de que o compartilhamento esteja configurado como "Qualquer pessoa com o link: Leitor")*

---

## ⚙️ 4. Como Fizemos (Resumo das Etapas)

1. **Tratamento (Aba `Vendas`):** Padronização dos registros de vendas, remoção de inconsistências/duplicidades e organização por local e faixa de horário.
2. **Preparação dos Relatos (Aba `Relatos`):** Captura automatizada dos relatos (colunas A a G) e enriquecimento/categorização complementar pela equipe de dados (colunas H e I) para alinhar locais, tags (Fila, Estoque, Pagamento, Elogio) e horários.
3. **Cruzamento (Aba `Cruzamento`):** Consolidação dos volumes de vendas com a incidência de reclamações por ponto de venda e horário, permitindo identificar onde a perda de receita ocorreu.
4. **Mapas de Calor:** Criação de matrizes visuais destacando a concentração de vendas versus a concentração de relatos negativos ao longo do evento.

---

## 🌡️ 5. Mapas de Calor

### Mapa de Calor – Vendas
![Mapa de vendas](imagens/mapa_vendas.png)

### Mapa de Calor – Relatos
![Mapa de relatos](imagens/mapa_relatos.png)

---

## ❓ 6. Respostas às 3 Perguntas (com os números que as sustentam)

> ⚠️ *Nota: Como a API de leitura do Drive retornou apenas o índice da aba `LEIA-ME` desta planilha, substitua os campos entre colchetes pelos valores exatos calculados nas abas `Cruzamento` e `Resumo`.*

1. **Pergunta 1 (Ex.: Qual foi o local/horário com maior gargalo operacional?):**
   * **Resposta:** `[Inserir resposta conforme aba Resumo]` — sustentado pelo número de **`[X]` vendas/relatos** registrados no período.
2. **Pergunta 2 (Ex.: Qual foi o principal motivo de perda de vendas/insatisfação?):**
   * **Resposta:** `[Inserir resposta conforme aba Resumo]` — representando **`[X%]` (`[N]` ocorrências)** do total de relatos negativos (destaque para problemas de *Fila*, *Estoque* e *Pagamento*).
3. **Pergunta 3 (Ex.: Qual o impacto estimado ou comparação entre os dias/turnos?):**
   * **Resposta:** `[Inserir resposta conforme aba Resumo]` — com variação de **`[R$ X / X%]`** entre os períodos analisados.

---

## 📋 7. O Resumo (Contrato de Saída – Aba `Resumo`)

Espelho exato dos 5 campos preenchidos na linha 2 da aba `Resumo`:

* **Campo 1 (`[Nome da Coluna A]`):** `[Valor da célula A2 da aba Resumo]`
* **Campo 2 (`[Nome da Coluna B]`):** `[Valor da célula B2 da aba Resumo]`
* **Campo 3 (`[Nome da Coluna C]`):** `[Valor da célula C2 da aba Resumo]`
* **Campo 4 (`[Nome da Coluna D]`):** `[Valor da célula D2 da aba Resumo]`
* **Campo 5 (`[Nome da Coluna E]`):** `[Valor da célula E2 da aba Resumo]`

---

## 💡 8. As 3 Recomendações para a Diretoria

1. **Recomendação 1 (Operação e Filas):** `[Inserir recomendação 1 da aba Resumo — ex: Redimensionar equipes de caixa e separar filas de compra e retirada nos horários de pico (19h30 às 22h30) no Bar Central e Praça de Alimentação.]`
2. **Recomendação 2 (Infraestrutura de Pagamento):** `[Inserir recomendação 2 da aba Resumo — ex: Garantir redundância de rede dedicada para maquininhas e totens cashless, evitando quedas de sinal durante os shows principais.]`
3. **Recomendação 3 (Gestão de Estoque e Insumos):** `[Inserir recomendação 3 da aba Resumo — ex: Implementar alertas de reposição preventiva de itens críticos (água, gelo, copos e pratos típicos) antes das 20h.]`
