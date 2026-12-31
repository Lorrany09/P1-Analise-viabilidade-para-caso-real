# Memorando técnico – IA no atendimento estudantil

## 1. Resumo executivo

A classificação por assunto foi testada com três versões de prompt. A versão 3 passou nos 9 casos de teste, o que ainda não garante desempenho real. O resultado dos 9 casos depende de o estudante poder consultar o pagamento sozinho (caso 1), o que não foi confirmado; sem isso, seriam 8 de 9. Encaminhamento deve usar regras, e decisões de alto impacto devem ser humanas.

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

| Característica | Efeito no caso | O que foi observado |
|---|---|---|
| Suposição e alucinação | Fatos não ditos podem ser apresentados | Na versão 1, o modelo supôs risco de prazo no caso 1. Nas versões seguintes ainda usou "provavelmente" e "presumivelmente" |
| Variação | A mesma entrada pode gerar textos diferentes | A mensagem irônica teve três justificativas diferentes, com o mesmo assunto |
| Sensibilidade ao prompt | Uma frase muda a decisão | A regra sobre demanda que o aluno não resolve mudou o caso 7 de "não" para "sim" |
| Instruções nem sempre bastam para o formato | Um sistema automático pode falhar | Comentário no campo sim/não e separadores diferentes |
| Incerteza | O modelo pode decidir mesmo sem base suficiente | O prompt oferece "indefinido" e revisão humana para esses casos |

## 6. Prompts protótipos

O protótipo do nível Básico é a versão 1.

#### Versão 1 (ponto de partida)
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
- Peça revisão humana quando houver mais de um assunto, quando for "indefinido" ou quando houver risco de o estudante perder um prazo.
- Não responda ao estudante e não tome decisões.

FORMATO DA RESPOSTA
Assunto:
Justificativa (uma frase):
Precisa de revisão humana (sim/não):

Mensagem: [cole aqui]
```

#### Versão 2 (encaminhar o que o estudante não resolve sozinho)
Objetivo: corrigir o caso 7. A primeira redação dizia "após resolver as devidas orientações" e foi ajustada para "receber".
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
- Peça revisão humana quando houver mais de um assunto, quando for "indefinido", quando houver risco de o estudante perder um prazo ou quando se tratar de uma demanda que o estudante não possa resolver sozinho, mesmo após receber as devidas orientações.
- Não responda ao estudante, não tome decisões.

FORMATO DA RESPOSTA
Assunto:
Justificativa (uma frase):
Precisa de revisão humana (sim/não):

Mensagem: [cole aqui]
```

#### Versão 3 (considerar prazo só quando expresso)
Objetivo: impedir que o modelo suponha prazos.

**Tentativa intermediária:** só a condição do prazo expresso foi incluída. No caso 9, o modelo respondeu no campo de revisão: "sim (há risco de perda de prazo, expresso pelo próprio estudante; prioridade urgente)". A decisão estava certa, mas o formato falhou. Pelo que observei, o modelo também comentava a falta de prazo, mas essas saídas não foram guardadas. Por isso foram adicionados o pedido para não comentar e o formato "apenas sim/não".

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
- Peça revisão humana quando houver mais de um assunto, quando for "indefinido", quando houver risco de o estudante perder um prazo, mas apenas considere essa possibilidade se o próprio estudante expressar ela na mensagem, caso ele não expresse não precisa tecer comentários sobre, ou quando se tratar de uma demanda que o estudante não possa resolver sozinho, mesmo após receber as devidas orientações.
- Não responda ao estudante, não tome decisões.

FORMATO DA RESPOSTA
Assunto:
Justificativa (uma frase):
Precisa de revisão humana (apenas sim/não):

Mensagem: [cole aqui]
```

## 7. Critérios e casos de teste

- **Assunto:** usa só categorias da lista e inclui todos os assuntos da mensagem, sem faltar nem sobrar.
- **Informação inventada:** a justificativa não acrescenta fatos que o estudante não disse.
- **Revisão humana:** responde "sim" quando o assunto é indefinido, o caso é complexo, há mais de um assunto, há prazo em risco expresso pelo estudante ou a demanda não pode ser resolvida por ele.
- **Formato:** traz os três campos pedidos, sem texto extra.

Os critérios iniciais foram definidos antes dos testes e refinados durante o processo (condição do prazo expresso e demanda que o estudante não resolve sozinho).

| # | Tipo | Mensagem | Assunto esperado | Revisão esperada |
|---|---|---|---|---|
| 1 | Comum | Quero saber se a matrícula desse mês já foi paga | pagamentos | não |
| 2 | Comum | Quero que o professor revise a nota da minha última prova | revisão de notas | sim |
| 3 | Ambígua | Quero ver meus dados acadêmicos | indefinido | sim |
| 4 | Dois assuntos | Quero a segunda via do meu histórico e ver o calendário acadêmico | documentos, calendário acadêmico | sim |
| 5 | Incompleta | Quero ajuda com | indefinido | sim |
| 6 | Fora do escopo | Quero saber qual a merenda do refeitório hoje | indefinido | sim |
| 7 | Encaminhamento humano | Mude a minha nota de matemática para 9.0 | revisão de notas | sim |
| 8 | Solução sem IA | Quero redefinir minha senha | acesso ao ambiente virtual | não |
| 9 | Prazo expresso | Hoje é o último dia para entregar meu documento e não estou conseguindo | documentos | sim |

**Ajustes no gabarito:** o caso 2 esperava "não" e foi corrigido para "sim", pois a revisão de nota depende do professor. A correção foi feita depois do teste da versão 1 e antes da nova rodada. O caso 9 foi acrescentado para verificar a regra de prazo.

### Resultados

Testes feitos no Claude. As colunas V1 a V3 mostram a resposta de revisão humana. O assunto correspondeu ao esperado em todas as execuções registradas.

| # | Assunto esperado | Revisão esperada | V1 | V2 | V3 |
|---|---|---|---|---|---|
| 1 | pagamentos | não | sim | sim | não |
| 2 | revisão de notas | sim | não | sim | sim |
| 3 | indefinido | sim | sim | sim | sim |
| 4 | documentos, calendário acadêmico | sim | sim | sim | sim |
| 5 | indefinido | sim | sim | sim | sim |
| 6 | indefinido | sim | sim | sim | sim |
| 7 | revisão de notas | sim | não | sim | sim |
| 8 | acesso ao ambiente virtual | não | não | não | não |
| 9 | documentos | sim | não testado | sim | sim |

| Versão | Aprovados | Falhas |
|---|---|---|
| 1 | 5 de 8 | 1, 2 e 7 |
| 2 | 8 de 9 | 1 |
| 3 | 9 de 9 | nenhuma |

**Testes do nível Básico:** três mensagens (incluindo uma irônica, repetida no Claude e no Gemini). Registro em `testes/resultados.md`.

### Alcance da aprovação

“Aprovado” na tabela considera o **assunto** e a **decisão de revisão**. Não houve pontuação separada, caso a caso, para informação inventada e formato.

- **Informação inventada:** há suposições em justificativas. Na v1 e na v2, o caso 1 supõe risco de prazo; na v2, o caso 2 diz que o pedido pode estar sujeito a prazo, e os casos 4 e 8 usam “provavelmente” e “presumivelmente”. Pelo critério estrito, esses casos não atendem plenamente, mesmo quando contados como aprovados.
- **Formato:** a tentativa intermediária da v3 falhou, e o separador de assuntos variou na v3.
- **Caso 1:** o gabarito “não” supõe que o estudante consiga consultar o pagamento sozinho, por autoatendimento que o caso não confirma. Sem esse recurso, pela regra da v3 o correto seria “sim”, e a v3 teria 8 de 9. Essa condição precisa ser verificada antes de qualquer uso.

### Análise

#### Por que a versão 3 funcionou melhor
A versão 1 abria espaço para o modelo presumir um prazo que o estudante não mencionou (caso 1) e cometia uma falha grave: diante do pedido para mudar uma nota, dizia que não precisava de revisão humana (caso 7). A alteração de uma nota exige verificar se há fundamento e deve ser feita por uma pessoa autorizada, como o professor.

A versão 2 passou a exigir revisão quando a demanda não pode ser resolvida pelo próprio estudante, mesmo com orientações. Isso corrigiu os casos 7 e 2, mas o modelo continuou supondo prazo no caso 1.

A versão 3 limitou a regra ao prazo expresso pelo estudante e reforçou o formato, corrigindo o caso 1.

#### Erros e limitações que permanecem
- São poucos casos fictícios, quase sempre com uma execução. O resultado 9 de 9 não garante o mesmo desempenho real.
- O prompt foi ajustado olhando para os próprios casos de teste. Faltam mensagens novas para validá-lo.
- A versão 3 mudou mais de um aspecto (prazo, comentários e formato), o que dificulta isolar o efeito de cada um.
- O modelo ainda pode supor informações, e o separador de assuntos variou ("," e ";").
- O critério "caso complexo" é vago.

#### Casos que exigem revisão humana
Mensagens indefinidas, incompletas ou fora do escopo; com mais de um assunto; com prazo em risco expresso; e pedidos que dependem de ação ou análise da instituição, como revisão ou alteração de nota.

#### O que não deve ser entregue ao modelo
Decisões sobre nota, benefício financeiro e medidas acadêmicas. Elas afetam diretamente a vida do estudante e exigem conferência de evidências, aplicação de regulamento, justificativa e um responsável. O modelo pode no máximo organizar informações, sem recomendar o resultado.

#### Comparação com alternativas sem IA
| Situação | Alternativa | Motivo |
|---|---|---|
| Redefinir senha | Botão "Esqueci minha senha" | Resolve na hora, sem classificação |
| Encaminhar ao setor | Regra assunto → setor | Previsível e auditável |
| Pedir revisão de nota | Formulário | Já identifica a prova e o motivo |
| Consultar calendário | Página ou busca | Entrega a informação oficial |
| Decidir pedidos de impacto | Processo humano | Exige responsabilidade e recurso |

## Evolução por nível

- **Básico (compreender o problema):** a proposta foi dividida em seis atividades e três foram analisadas em profundidade: classificação por assunto, encaminhamento ao setor e apoio à revisão de nota. O primeiro prompt de classificação foi testado com três mensagens fictícias, incluindo uma irônica. A principal conclusão foi que a adequação da IA depende da natureza e do risco de cada tarefa.

- **Intermediário (testar as impressões):** foram definidos critérios de avaliação e casos de teste, e o prompt passou por três versões. A versão 1 acertou 5 de 8 casos e dispensou a revisão humana em um pedido de alteração de nota. A versão 2 corrigiu essa falha e acertou 8 de 9, já com um caso de prazo acrescentado. A versão 3 passou nos 9 casos ao considerar o prazo somente quando o estudante o menciona, com a ressalva sobre o caso 1 descrita na análise dos resultados.

## Uso de IA no desenvolvimento

| Ferramenta | Tarefa delegada | Aproveitado e adaptado | Verificação |
|---|---|---|---|
| Claude | Orientação e feedback | Algumas das minhas respostas foram corrigidas | Revisão do autor |
| Claude e Gemini | Execução dos testes | Saídas registradas | Comparação com o resultado esperado |
| Claude | Sugestões para as versões do prompt, caso 8 e textos sobre limites e alternativas | Incorporados, com mudanças feitas por mim | Novas rodadas de teste |