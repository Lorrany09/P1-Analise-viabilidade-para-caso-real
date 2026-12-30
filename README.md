# Análise de Viabilidade de IA no Atendimento Estudantil

> **Pergunta motriz:** *Esse problema deveria realmente ser resolvido com inteligência artificial?*

Compreensão do problema, análise inicial e primeiro prompt protótipo para o atendimento de uma instituição de ensino digital.

---

## Resumo do Caso e Objetivo

A instituição recebe milhares de mensagens mensais de estudantes sobre matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual e solicitações administrativas. As mensagens podem conter dados pessoais, financeiros e acadêmicos.

A direção considera usar IA para classificar, priorizar e encaminhar mensagens, redigir e enviar respostas e apoiar decisões. O objetivo não é construir o sistema, e sim analisar antes:

- onde um LLM agrega valor;
- onde uma solução mais simples é suficiente;
- onde a revisão humana é necessária;
- quais decisões não devem ser entregues à IA.

---

## Análise Inicial

| Funcionalidade analisada | Conclusão |
|---|---|
| Classificação por assunto | Adequada a um LLM, com revisão nos casos duvidosos |
| Encaminhamento ao setor | Uma regra resolve |
| Apoio à revisão de nota | IA apenas como apoio; a decisão é do professor |

---

## Artefatos da Entrega

- **[Memorando Técnico](./MEMORANDO_TECNICO.md):** decomposição do problema, análise das funcionalidades, prompt protótipo e testes iniciais.
- **[Resultados dos testes](./testes/resultados.md):** saídas obtidas com os modelos.

---

## Estrutura dos Arquivos

```
.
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

1. Abra o [memorando](./MEMORANDO_TECNICO.md) e copie o prompt na seção **6. Prompt**.
2. Em uma conversa nova para cada mensagem, cole o prompt e substitua `[cole aqui]`.
3. Use as mensagens da seção **7. Testes iniciais**.
4. Compare a resposta com o assunto esperado e a necessidade de revisão. As saídas podem variar.

---

## Evolução Incremental (Tags)

- **`p1-basico`:** decomposição do atendimento, análise de três funcionalidades, primeiro prompt e testes iniciais.

---

## Autor

**[Lorrany Queiroz Dantas Vital](https://github.com/Lorrany09)**