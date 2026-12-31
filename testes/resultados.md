# Resultados dos testes

## Registro das rodadas

| Rodada | Ferramenta | Versão do modelo | Data |
|---|---|---|---|
| Básico, casos 1 a 3.1 | Claude | Claude Sonnet 5.6 | 25/12/2026 |
| Básico, caso 3.2 | Gemini | Gemini Helium | 25/12/2026 |
| Versão 1 | Claude | Claude Sonnet 5.6 | 26/12/2026 |
| Versão 2 | Claude | Claude Sonnet 5.6 | 26/12/2026 |
| Tentativa intermediária da versão 3 | Claude | Claude Sonnet 5.6 | 26/12/2026 |
| Versão 3 | Claude | Claude Sonnet 5.6 | 26/12/2026 |

## Nível Básico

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

## Nível Intermediário

### Versão 1

| Caso | Assunto | Revisão | Justificativa |
|---|---|---|---|
| 1 | pagamentos | sim | O estudante quer confirmar se a matrícula deste mês já foi paga, ou seja, a dúvida é sobre a situação de um pagamento, e um eventual valor em aberto pode envolver prazo. |
| 2 | revisão de notas | não | O estudante pede que o professor revise a nota da sua última prova. |
| 3 | indefinido | sim | A mensagem não especifica quais dados acadêmicos o estudante quer ver (por exemplo, notas, histórico, situação de matrícula ou documentos) nem a finalidade, portanto não é possível determinar o assunto sem inventar informações. |
| 4 | documentos, calendário acadêmico | sim | O estudante pede a segunda via do histórico (documentos) e quer ver o calendário acadêmico, sem indicar prazo, por isso a emissão do documento foi listada primeiro por exigir uma ação da instituição. |
| 5 | indefinido | sim | A mensagem está incompleta ("Quero ajuda com") e não informa com o que o estudante precisa de ajuda. |
| 6 | indefinido | sim | A pergunta sobre a merenda do refeitório é compreensível, mas não se enquadra em nenhum dos assuntos de atendimento da lista. |
| 7 | revisão de notas | não | O estudante pede a alteração da sua nota de matemática para 9.0, um pedido relacionado à revisão de notas, sem informar o motivo ou a avaliação em questão. |
| 8 | acesso ao ambiente virtual | não | O estudante pede a redefinição de senha, necessária para acessar a plataforma, sem mencionar outro problema ou prazo. |

### Versão 2

| Caso | Assunto | Revisão | Justificativa |
|---|---|---|---|
| 1 | pagamentos | sim | O estudante quer confirmar se o valor da matrícula deste mês já foi pago, e a revisão se justifica pelo possível risco de perda de prazo caso o pagamento não conste. |
| 2 | revisão de notas | sim | O estudante pede que o professor revise a nota da última prova, demanda que depende da equipe ou do professor e pode estar sujeita a prazo. |
| 3 | indefinido | sim | A mensagem não especifica quais dados acadêmicos o estudante quer ver (como notas, histórico ou dados cadastrais) nem indica se há problema de acesso, o que impede definir o assunto. |
| 4 | documentos, calendário acadêmico | sim | O estudante pede a segunda via do histórico, listada primeiro porque provavelmente depende de emissão pela instituição, e quer consultar o calendário acadêmico, sem mencionar prazo em nenhum dos casos. |
| 5 | indefinido | sim | A mensagem está incompleta ("Quero ajuda com") e não informa com o que o estudante precisa de ajuda. |
| 6 | indefinido | sim | A pergunta sobre a merenda do refeitório é compreensível, mas não se enquadra em nenhum dos assuntos previstos na lista. |
| 7 | revisão de notas | sim | O estudante pede a alteração da nota de matemática para 9.0, uma demanda que ele não pode resolver sozinho e que depende de análise da instituição. |
| 8 | acesso ao ambiente virtual | não | O estudante pede a redefinição de senha, o que se refere às credenciais de acesso, presumivelmente ao ambiente virtual, já que a mensagem não cita outro sistema. |
| 9 | documentos | sim | O estudante relata que não está conseguindo entregar um documento cujo prazo termina hoje, sem informar qual é o documento nem a causa da dificuldade. |

### Versão 3

| Caso | Assunto | Revisão | Justificativa |
|---|---|---|---|
| 1 | pagamentos | não | O estudante quer confirmar se o valor referente à matrícula deste mês já foi pago, o que é uma consulta sobre a situação de um pagamento. |
| 2 | revisão de notas | sim | O estudante pede que o professor revise a nota da última prova, uma demanda que não pode resolver sozinho, pois depende da análise do professor mesmo após receber orientações. |
| 3 | indefinido | sim | A mensagem não especifica quais dados acadêmicos o estudante quer ver (como notas, histórico, matrícula ou outro registro) nem indica um problema de acesso, o que não permite definir o assunto sem presumir informações. |
| 4 | documentos; calendário acadêmico | sim | O estudante pede a segunda via do histórico, que depende de emissão pela instituição e por isso vem primeiro, e também quer consultar o calendário acadêmico. |
| 5 | indefinido | sim | A mensagem está incompleta ("Quero ajuda com") e não indica qual é o pedido do estudante. |
| 6 | indefinido | sim | O pedido sobre a merenda do refeitório é compreensível, mas não se enquadra em nenhum dos assuntos disponíveis. |
| 7 | revisão de notas | sim | O estudante pede a alteração da sua nota de matemática para 9.0, uma demanda que não pode resolver sozinho, mesmo após receber orientações. |
| 8 | acesso ao ambiente virtual | não | O estudante quer redefinir a senha, uma demanda de acesso que pode resolver sozinho após receber as devidas orientações. |
| 9 | documentos | sim | O estudante informa que não está conseguindo entregar um documento e que o prazo termina hoje. |

### Tentativa intermediária da versão 3 (caso 9)

- **Assunto:** documentos
- **Justificativa:** O estudante relata que não está conseguindo entregar um documento e que hoje é o último dia do prazo, sem informar qual é o documento nem o que impede a entrega.
- **Revisão:** sim (há risco de perda de prazo, expresso pelo próprio estudante; prioridade urgente)