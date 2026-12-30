# Memorando técnico – IA no atendimento estudantil

## 1. Resumo executivo

A decisão de usar IA depende da natureza e do risco de cada funcionalidade. A classificação por assunto é uma boa candidata a LLM, com revisão nos casos duvidosos. O encaminhamento é resolvido melhor com regras. Na revisão de nota, a IA pode apenas apoiar, e a decisão é do professor. Esta é a análise inicial do nível Básico.

## 2. Contexto

Uma instituição de ensino digital recebe milhares de mensagens mensais de estudantes sobre matrícula, documentos, pagamentos, calendário, notas, acesso ao ambiente virtual e solicitações administrativas. As mensagens podem conter dados pessoais e financeiros. Antes de desenvolver qualquer solução, é preciso avaliar onde a IA é adequada.

## 3. Decomposição do problema

| Atividade | Tipo de tarefa | Explicação |
|---|---|---|
| Classificar por assunto | Interpretação e decisão (baixo impacto) | Ler a mensagem, entendê-la e escolher a categoria |
| Identificar prioridade | Interpretação e decisão | Entender a situação do estudante e definir a urgência |
| Encaminhar ao setor | Consulta e regra | Buscar o setor do assunto e redirecionar |
| Produzir rascunho | Interpretação, consulta e geração de texto | Entender o pedido, buscar a informação oficial e redigir |
| Enviar respostas simples | Interpretação, regra, decisão e geração de texto | Verificar se o caso é simples antes de enviar; casos complexos vão para uma pessoa |
| Apoiar decisões | Consulta e interpretação | Reunir e resumir informações; quem decide é uma pessoa |

## 4. Análise das funcionalidades

- **Adequada a um LLM:** classificação por assunto, pois exige interpretar texto livre e o risco é relativamente baixo.
- **Resolvível de forma mais simples:** encaminhamento ao setor, pois uma regra basta.
- **Decisão de impacto relevante:** apoio à revisão de nota, pois afeta diretamente a vida acadêmica do estudante.

**Objetivos das funcionalidades aprofundadas:** classificar serve para organizar as mensagens; encaminhar, para levá-las a quem pode resolvê-las; apoiar a revisão de nota, para reunir o que o professor precisa conferir.

| Funcionalidade | Uso possível de IA | Principais riscos | Recomendação inicial |
|---|---|---|---|
| Classificação | Sugerir assuntos | Erro, assunto omitido, atraso | IA com revisão humana |
| Encaminhamento | Não é necessário | Setor errado, exposição de dados | Solução sem IA |
| Revisão de nota | Apenas resumir informações | Invenção, omissão, viés | IA só como apoio; decisão humana |

#### 4.1 Classificação por assunto

1. **Entrada:** a mensagem do estudante.
2. **Resultado esperado:** o assunto (ou assuntos) da mensagem.
3. **LLM é adequado?** Sim. O risco não é alto, e a IA pode sugerir a classificação para o atendente apenas conferir. O ganho de tempo ainda não foi medido.
4. **Erros possíveis:** escolher o assunto errado (tratar um problema de pagamento como matrícula) ou classificar de forma incompleta, considerando só um dos assuntos da mensagem.
5. **Impacto:** confusão e atraso; um problema pode não ser resolvido no tempo adequado.
6. **Alternativa mais simples:** uma lista de palavras comuns para cada assunto. Se a palavra aparece na mensagem, ela recebe aquela classe. A diferença é que o LLM tende a compreender melhor contexto e ironia, embora também possa errar.
7. **Revisão humana:** em alguns casos, como mensagens com vários assuntos ou pouco claras, porque o LLM está sujeito a erros. Como o risco é baixo, não precisa revisar tudo.

#### 4.2 Encaminhamento ao setor

1. **Entrada:** a classificação da mensagem.
2. **Resultado esperado:** a mensagem no setor correto.
3. **LLM é adequado?** Não é necessário. Com o assunto já definido, regras resolvem.
4. **Erros possíveis de um LLM:** confundir-se e enviar ao setor errado.
5. **Impacto:** exposição de dados a quem não precisava vê-los e atraso no atendimento.
6. **Alternativa mais simples:** uma função com uma tabela de assuntos e setores, fácil de ampliar.

```python
setores = {
    "pagamentos": "Financeiro",
    "matrícula": "Secretaria",
    "acesso ao ambiente virtual": "Suporte de TI",
}
setor = setores.get(assunto, "Triagem humana")
```

7. **Revisão humana:** sim, para conferir se a lógica não falha e atualizar a tabela. Assuntos fora da lista vão para uma pessoa. Os setores do exemplo são ilustrativos.

#### 4.3 Apoio à revisão de nota

1. **Entrada:** o pedido do estudante, a prova com as respostas, os critérios de correção e o regulamento. Dados desnecessários, como o histórico completo, não devem ser enviados.
2. **Resultado esperado:** um resumo organizado da situação para o professor, sem recomendar a decisão.
3. **LLM é adequado?** Sim, apenas como apoio, para centralizar as informações. Ele não deve decidir.
4. **Erros possíveis:** inventar informações (alucinação), ocultar dados ou apresentá-los de forma enviesada.
5. **Impacto:** o estudante pode ser prejudicado, por exemplo ficando com uma nota errada.
6. **Alternativa mais simples:** um formulário em que o aluno indica a questão e o motivo, com um sistema que confere o prazo e anexa a prova e os critérios para o professor.
7. **Revisão humana:** obrigatória. O professor pode usar o resumo para agilizar o trabalho, mas deve conferir os dados e tomar a decisão.

## 5. Funcionamento e limitações dos LLMs

Um LLM gera texto a partir de padrões aprendidos. Uma resposta bem escrita não é garantia de que esteja correta.

Nos testes iniciais, as respostas sobre a mensagem irônica variaram no texto, com o mesmo assunto. O modelo também pode inventar informações e é sensível ao prompt.

## 6. Prompt protótipo

```
CONTEXTO
Você apoia a equipe de atendimento de uma instituição de ensino digital.

TAREFA
Classifique a mensagem de um estudante por assunto.

INSTRUÇÕES
- Use somente estes assuntos: matrícula, documentos, pagamentos,
  calendário acadêmico, revisão de notas, acesso ao ambiente virtual,
  solicitação administrativa, indefinido.
- Se houver mais de um assunto, liste todos, começando pelo mais urgente.
- Se não der para entender o pedido, use "indefinido". Não invente informações.
- Peça revisão humana quando houver mais de um assunto, quando for
  "indefinido" ou quando houver risco de o estudante perder um prazo.
- Não responda ao estudante e não tome decisões.

FORMATO DA RESPOSTA
Assunto:
Justificativa (uma frase):
Precisa de revisão humana (sim/não):

Mensagem: [cole aqui]
```

## 7. Testes iniciais

**Mensagens fictícias:**
1. "Não consigo entrar na plataforma, diz que minha senha está errada."
2. "Paguei o boleto, mas minha matrícula continua bloqueada e as aulas começam amanhã."
3. "Parabéns pelo sistema, adorei passar a tarde tentando e não conseguir nada."

| Teste | IA | Assunto | Justificativa retornada | Revisão |
|---|---|---|---|---|
| 1 | Claude | acesso ao ambiente virtual | O estudante relata que não consegue entrar na plataforma por causa de uma mensagem de senha incorreta. | não |
| 2 | Claude | pagamentos, matrícula | O estudante informa ter pago o boleto, mas a matrícula continua bloqueada com as aulas começando amanhã, o que torna urgente verificar o pagamento para o desbloqueio. | sim |
| 3 | Claude | indefinido | A mensagem é uma reclamação irônica sobre não ter conseguido usar "o sistema", mas não informa o que o estudante tentava fazer nem qual problema ocorreu, o que impede confirmar se é acesso ao ambiente virtual ou outro serviço. | sim |
| 3.1 | Claude | indefinido | A mensagem é uma reclamação irônica sobre não conseguir fazer algo em um "sistema", mas não informa o que o estudante tentava fazer nem qual sistema era, o que impede identificar o assunto. | sim |
| 3.2 | Gemini | indefinido | O estudante expressa frustração com o sistema, mas não especifica qual problema enfrentou nem qual solicitação deseja fazer. | sim |

#### Análise dos resultados
- Os resultados seguiram o que o prompt pedia.
- A mensagem irônica foi repetida por testar uma situação mais difícil. Como as duas primeiras respostas foram muito parecidas, também foi testada em outra IA.
- Assunto e revisão não mudaram entre as três execuções; variou o texto da justificativa. O Claude mencionou a ironia; a justificativa do Gemini falou apenas em frustração.
- **Limitação:** são poucos exemplos fictícios. Eles não permitem medir a taxa de acerto nem garantem o mesmo comportamento com mensagens reais.

## Evolução por nível

- **Básico:** decomposição, análise de três funcionalidades, primeiro prompt e testes iniciais.

## Uso de IA no desenvolvimento

| Ferramenta | Tarefa delegada | Aproveitado e adaptado | Verificação |
|---|---|---|---|
| Claude | Orientação e feedback | Algumas das minhas respostas foram corrigidas | Revisão do autor |
| Claude e Gemini | Execução dos testes | Saídas registradas | Comparação com o resultado esperado |