# Plano preliminar de pesquisa

## Objetivo

Investigar se características extraídas dos fluxos de uma rede industrial de IoT ajudam a estimar o risco de uma tentativa futura de movimentação lateral e se essa estimativa pode orientar decisões de acesso. O cenário simulado é uma proposta para discussão com a orientação.

## Como formular a previsão

Para cada dispositivo e instante de decisão, resumir os registros anteriores em uma janela de observação. Um atributo candidato é o número de destinos distintos contatados pelo dispositivo nessa janela. Definir um intervalo futuro e verificar, pelas anotações do cenário, se ocorreu nele o evento de interesse. A duração das duas janelas dependerá da frequência dos registros e dos requisitos do serviço.

O rótulo precisa considerar a finalidade da comunicação. Por exemplo, uma conexão rara durante uma manutenção programada pode ser legítima. Para avaliar antecipação, será necessário registrar o instante da previsão e o início do evento de referência.

## Avaliação proposta

| Questão | Como investigar |
| --- | --- |
| O modelo antecipa eventos em registros posteriores? | Separar treino e teste por tempo, evitando sobreposição das janelas e uso de informações futuras. Registrar eventos antecipados, eventos perdidos, falsos alertas e antecedência do aviso. |
| A estimativa de risco melhora a decisão de acesso? | Aplicar ao mesmo conjunto de eventos uma política fixa, definida pela função dos dispositivos, e uma política adaptativa. Comparar a proporção de comunicações indevidas permitidas e de comunicações legítimas bloqueadas. |
| Qual o efeito sobre a operação? | Acompanhar a entrega das mensagens essenciais, o atraso, a perda de pacotes e o cumprimento dos prazos previstos para o serviço. |

Um modelo simples poderá servir de referência inicial. A inclusão de aprendizado profundo dependerá do volume de dados, da pergunta experimental e do ganho observado na comparação.

## Decisões para a orientação

1. Delimitar o serviço industrial, os dispositivos envolvidos e as comunicações essenciais.
2. Definir o evento a prever, a antecedência útil e a origem dos rótulos.
3. Escolher entre registros existentes e um cenário simulado, verificando se os dados permitem avaliar a pergunta.
4. Definir o critério para converter risco em uma restrição de acesso e o impacto operacional aceitável.

## Leituras a aprofundar

A revisão seguinte deve buscar trabalhos sobre Zero Trust e microsegmentação em tecnologia operacional e estudos de aprendizado de máquina com tráfego industrial rotulado. Interessam especialmente a forma de obter os rótulos, a separação temporal dos dados e os efeitos dos falsos alertas sobre a operação.
