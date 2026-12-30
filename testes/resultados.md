# Resultados dos testes

## Registro das rodadas

| Rodada | Ferramenta | Versão do modelo | Data |
|---|---|---|---|
| Básico, casos 1 a 3.1 | Claude | Claude Sonnet 5.6 | 25/12/2026 |
| Básico, caso 3.2 | Gemini | Gemini Helium | 25/12/2026 |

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