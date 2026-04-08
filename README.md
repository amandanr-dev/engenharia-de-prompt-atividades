# Projeto de Engenharia de Prompts
**Nome:** Amanda Nunes Rodrigues  
**RGM:** 48185965

---

## 🚀 Aula 5: Entrega 1 - Refinamento de Prompt

### 1. Diagnóstico do Prompt Original
* **Prompt Original:** "Faça um protótipo de uma empresa que vende marmita fit, o nome da empresa é Shape Food."
* **Sinal de Prompt Ruim:** Genérico.
* **Problema:** O termo "protótipo" é vago. O modelo não sabe se o objetivo é um plano de negócios, design, cardápio ou marketing. O resultado tende a ser uma lista rasa de ideias óbvias.

### 2. Refinamento (Versão Evoluída)
Para o refinamento, utilizei **Role Prompting** (Especialista em Business), **Chain of Thought** (passo a passo) e **Few-Shot** (exemplo de tom de voz).

> **Novo Prompt:** > Você é um consultor sênior de branding e novos negócios. Vou te fornecer o nome de uma empresa e quero que você crie um protótipo operacional estruturado seguindo um raciocínio lógico (Chain of Thought).
>
> **Diretrizes de Raciocínio:**
> 1. Defina o público-alvo específico.
> 2. Crie o Diferencial Competitivo.
> 3. Estruture o Menu com base em objetivos nutricionais.
> 4. Desenhe o modelo de logística/entrega.
>
> **Exemplo de Tom de Voz (Few-Shot):** > *Empresa: "Burger Green" -> Abordagem: Sustentável, urbana, focado em embalagens biodegradáveis e ingredientes de produtores locais.*
>
> **Tarefa:** Agora, aplique essa estrutura para a empresa: **Shape Food (Marmitas Fit)**. Pense passo a passo antes de entregar a resposta final.

### 3. Registro da Evolução

| Versão | Conteúdo | Diagnóstico/Mudança |
| :--- | :--- | :--- |
| **Original** | "Faça um protótipo de uma empresa..." | Genérico: Carece de contexto e gera respostas superficiais. |
| **Refinada** | Inclusão de Persona, CoT e Exemplos. | Estruturado: Guia a IA para um plano acionável e evita alucinações. |

### Conclusão
O prompt deixou de ser uma pergunta solta e virou um guia. O uso de exemplos e o pedido de raciocínio passo a passo fez a IA entender o contexto da **Shape Food**, entregando um protótipo específico e direcionado. 

---

## 📚 Aula 5: Entrega 2 - Desafio de Geopolítica (Estratégias Avançadas)

**Integrantes:** Amanda Nunes Rodrigues e Emilly França Gama  
**IA Utilizada:** Google Gemini

### 1. Comparativo de Prompts: Do Vago ao Mestre

| Tipo de Prompt | Estratégia Utilizada | Resultado Obtido |
| :--- | :--- | :--- |
| **Vago** | Pergunta direta e simples. | Resposta genérica e informativa, mas pouco útil para estudo profundo. |
| **Mestre** | Persona (Professor), Contexto, Instrução, Formato e Output. | Guia estruturado com foco em Realismo Político e causas reais. |
| **Refinado** | Restrições Progressivas e Termos Técnicos. | Material de revisão acadêmica, conciso e com simulado de prova. |

### 2. O Prompt Mestre Completo (5 Pilares)
> **Papel:** Você é um professor de Geopolítica e Relações Internacionais.  
> **Contexto:** Estou estudando para uma prova de Atualidades e História Contemporânea...  
> **Instrução:** Resuma os 3 principais focos de tensão atual...  
> **Formato:** Use tópicos (bullet points).  
> **Output:** Guia direto com conclusão sobre "Guerra Híbrida".

### 3. Técnica de Refinamento Aplicada
Para transformar a resposta em um material de estudo de alta performance, aplicamos as seguintes restrições:
* Eliminação de teorias da conspiração.
* Limite de 500 palavras.
* Destaque em **negrito** para termos-chave (soberania, hegemonia, sanções).
* Criação de perguntas dissertativas para fixação.

### 4. Conclusão da Evolução
A evolução dos prompts permitiu sair de uma resposta passiva ("o que é") para uma resposta ativa e pedagógica ("como isso cai na prova"). O uso de restrições garantiu que a IA se mantivesse dentro de fatos geopolíticos reais de 2024-2026, tornando a ferramenta um tutor de estudos confiável.
