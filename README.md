# Análise de Viabilidade de IA no Atendimento Estudantil

> **Pergunta motriz:** *Esse problema deveria realmente ser resolvido com inteligência artificial?*

Análise do problema, iteração de prompts, critérios e testes para o atendimento de uma instituição de ensino digital.

---

## Resumo do Caso e Objetivo

A instituição recebe milhares de mensagens mensais de estudantes sobre matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual e solicitações administrativas. As mensagens podem conter dados pessoais, financeiros e acadêmicos.

A direção considera usar IA para classificar, priorizar e encaminhar mensagens, redigir e enviar respostas e apoiar decisões. O objetivo não é construir o sistema, e sim analisar antes:

- onde um LLM agrega valor;
- onde uma solução mais simples é suficiente;
- onde a revisão humana é necessária;
- quais decisões não devem ser entregues à IA.

---

## Resultados dos Testes da Classificação

| Versão do prompt | Principal mudança | Casos aprovados |
|---|---|---|
| v1 | Ponto de partida | 5 de 8 |
| v2 | Revisão humana para o que o estudante não resolve sozinho | 8 de 9 |
| v3 | Prazo considerado só quando expresso e ajuste de formato | 9 de 9* |

\*O resultado dos 9 casos depende de o estudante poder consultar o pagamento sozinho (caso 1), o que não foi confirmado; sem isso, seriam 8 de 9.

A amostra é pequena e o prompt foi ajustado sobre os próprios casos. O resultado não garante o mesmo desempenho com mensagens reais.

---

## Artefatos da Entrega

- **[Memorando Técnico](./MEMORANDO_TECNICO.md):** análise das funcionalidades, limitações dos LLMs, três versões do prompt, critérios e casos de teste.
- **[Resultados dos testes](./testes/resultados.md):** saídas obtidas com os modelos.

---

## Estrutura dos Arquivos

```
P1-Analise-viabilidade-para-caso-real/
├── testes/
│   └── resultados.md
├── README.md
└── MEMORANDO_TECNICO.md
```

---

## Ferramentas Utilizadas

- **Claude:** orientação, redação e execução dos testes.
- **Gemini:** uma repetição do teste com mensagem irônica.
- **Git e GitHub:** controle de versão e publicação.
- **Markdown:** documentação.

---

## Como Reproduzir os Testes

Use somente mensagens fictícias.

1. Abra o [memorando](./MEMORANDO_TECNICO.md) e copie o prompt na seção **6. Prompts**.
2. Em uma conversa nova para cada mensagem, cole o prompt e substitua `[cole aqui]`.
3. Use as mensagens da seção **7. Critérios e casos de teste**.
4. Compare a resposta com os critérios e o resultado esperado. As saídas podem variar.

---

## Evolução Incremental (Tags)

- **`p1-basico`:** decomposição do atendimento, análise de três funcionalidades, primeiro prompt e testes iniciais.
- **`p1-intermediario`:** critérios de avaliação, nove casos de teste, três versões do prompt e comparação dos resultados.

---

## Autor

Desenvolvido por **Lorrany Queiroz Dantas Vital**