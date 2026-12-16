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

* **Planilha:** [Planilha Equipe ANONIMATO – Desafio 03 (Festival Ilha do Som)](https://github.com/assuncaod13/Anonimato-desafio03-festival-ilha-do-som/blob/main/_Planilha%20Equipe%20ANONIMATO%20%E2%80%93%20Desafio%2003%20(Festival%20Ilha%20do%20Som).xlsx)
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
![Mapa de vendas]([(https://github.com/assuncaod13/Anonimato-desafio03-festival-ilha-do-som/blob/main/mapa%20de%20vendas.png))

### Mapa de Calor – Relatos
![Mapa de relatos](https://github.com/assuncaod13/Anonimato-desafio03-festival-ilha-do-som/blob/main/mapa%20relatos.png)

---

## ❓ 6. Respostas às 3 Perguntas (com os números que as sustentam)

> ⚠️ *Nota: Como a API de leitura do Drive retornou apenas o índice da aba `LEIA-ME` desta planilha, substitua os campos entre colchetes pelos valores exatos calculados nas abas `Cruzamento` e `Resumo`.*

1. **Pergunta 1 (Ex.: Qual foi o local/horário com maior gargalo operacional?):**
  - **Resposta:** `Praça de Alimentação, 20h - 22h` — sustentado pelo número de **`10` relatos** registrados nesse ponto crítico.
2. **Pergunta 2 (Ex.: Qual foi o principal motivo de perda de vendas/insatisfação?):**
  - **Resposta:** `Estoque` — principal fator identificado nos registros operacionais do período crítico (com destaque também para falhas de infraestrutura/pagamento no horário de pico).
3. **Pergunta 3 (Ex.: Qual o impacto estimado ou comparação entre os dias/turnos?):**
  - **Resposta:** Queda expressiva no desempenho comercial durante o gargalo operacional — com variação de **`-18,50%`** nas vendas entre os períodos analisados.
---

## 📋 ## 7. O Resumo (Contrato de Saída – Aba `Resumo`)

Espelho exato dos 5 campos preenchidos na linha 2 da aba `Resumo`:

- **Campo 1 (`ponto_critico`):** `Praça de Alimentação, 20h - 22h`
- **Campo 2 (`principal_motivo`):** `Estoque`
- **Campo 3 (`qtd_relatos_ponto_critico`):** `10`
- **Campo 4 (`variacao_vendas`):** `-18,50%`
- **Campo 5 (`recomendacoes`):**
  > 1) Redimensionar o estoque de insumos na Praça de Alimentação (especialmente pratos típicos como arroz de cuxá, camarão e caranguejo) e criar pontos de reposição rápida antes das 20h para evitar rupturas no pico do jantar.
  > 2) Reforçar a infraestrutura de rede dedicada para as maquininhas e o sistema de fichas/cashless na Praça de Alimentação e nos bares entre 20h e 22h, período que concentrou o maior volume de transações recusadas.
---

## 💡 8. As 3 Recomendações para a Diretoria

1. **Recomendação 1 (Gestão de Estoque e Insumos):** Redimensionar o estoque de insumos na Praça de Alimentação (especialmente pratos típicos como arroz de cuxá, camarão e caranguejo) e criar pontos de reposição rápida antes das 20h para evitar rupturas no pico do jantar.[cite: 1, 2]
2. **Recomendação 2 (Infraestrutura de Pagamento):** Reforçar a infraestrutura de rede dedicada para as maquininhas e o sistema de fichas/cashless na Praça de Alimentação e nos bares entre 20h e 22h, período que concentrou o maior volume de transações recusadas.[cite: 1, 2]
3. **Recomendação 3 (Operação e Filas):** *(Não consta na imagem enviada — inserir aqui a 3ª recomendação adicionada à célula `E2` da aba `Resumo`, por exemplo: redimensionar equipes e criar fluxos rápidos de atendimento/retirada nos pontos críticos durante o pico de 20h às 22h.)*[cite: 1, 2]
