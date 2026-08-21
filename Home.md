# Evently - Gestão de Eventos Corporativos
 
## 1. Identificação da Equipe
 
**Nome do Produto:** Evently - Gestão de Eventos Corporativos
 
**Integrantes:**
- Gabriel Afonso dos Santos
- Giovane Contreras Oba
- Gustavo Trovó Ramos de Souza
- Igor de Araujo Borges
## 2. Descrição do Domínio
 
Eventos - O sistema atua no domínio de eventos corporativos fechados, realizados por meio de convite.
 
## 3. Objetivo do Sistema
 
Oferecer uma plataforma para gestão de eventos corporativos por convite que garanta que o participante chegue ao evento informado e preparado, e que dê ao organizador controle efetivo sobre quem confirmou, quem desistiu e quem de fato compareceu no evento.
 
## 4. Usuários do Sistema
 
| Usuário | Descrição |
|---|---|
| Organizador do Evento | Representante da empresa que cria o evento. |
| Convidado / Participante | Pessoa que recebe o convite nominal. |
| Operador de Portaria | Atua no local do evento registrando entrada e saída dos participantes. |
 
## 5. Funcionalidades Principais
 
| ID | Funcionalidade | Descrição Resumida |
|---|---|---|
| F01 | Cadastro e autenticação de usuários | Permite o registro do convidado a partir do convite recebido e o acesso autenticado à plataforma, com perfis distintos de permissão para organizador, participante, portaria e palestrante. |
| F02 | Emissão e rastreamento de convites | Permite ao organizador emitir convites nominais para o evento e acompanhar a situação de cada um — enviado, visualizado, confirmado, recusado, transferido ou expirado. Mantém histórico completo de cada convite. |
| F03 | Confirmação de presença | Permite ao convidado confirmar ou recusar sua participação. A confirmação valida a vigência do convite e a disponibilidade de vagas, e é o marco que dispara a liberação do material preparatório. |
| F04 | Liberação e acesso à trilha de preparo | Disponibiliza automaticamente, no ato da confirmação, o conjunto de materiais preparatórios vinculados ao evento — leituras, vídeos e resumos organizados por tema e ordem de consumo. |
| F05 | Acompanhamento de progresso do preparo | Registra o consumo de cada item da trilha pelo participante e calcula seu nível de preparo. Permite ao organizador visualizar o grau de preparo agregado do público antes do evento. |
| F06 | Guia operacional do evento | Reúne em um único lugar as informações práticas do evento: cronograma detalhado por horário, palestrantes e suas sessões, oferta de alimentação, local e rota de acesso, condições de acessibilidade e disponibilidade de tomadas, com aviso sobre necessidade de carregador portátil. |
| F07 | Registro de entrada e saída | Registra o momento de entrada e de saída de cada participante no dia do evento, permitindo apurar presença efetiva, tempo de permanência e ocupação do espaço ao longo da programação. |
| F08 | Gestão de desistência e transferência de convite | Permite ao participante informar desistência e, quando a regra do evento autoriza, solicitar a transferência do convite a um substituto indicado, preservando a vaga e reiniciando o ciclo de confirmação e preparo para o novo convidado. |
| F09 | Painel de acompanhamento do evento | Consolida para o organizador os indicadores do evento: convites emitidos, taxa de confirmação, desistências, transferências, nível médio de preparo e comparecimento efetivo. |
 
## 6. Justificativa do Projeto
 
O tema foi escolhido por combinar um domínio de fácil compreensão por toda a equipe com um diferencial de produto que sustenta discussão técnica ao longo de todo o semestre.
 
Quanto ao problema resolvido, eventos corporativos por convite concentram três falhas recorrentes que o sistema ataca diretamente:
 
1. **A cadeira vazia** — como não há custo financeiro para o convidado desistir, a taxa de ausência é alta, e sem um mecanismo formal de desistência e substituição a vaga simplesmente se perde.
2. **O participante despreparado** — o convidado chega sem saber o que esperar, e o conteúdo do evento é subaproveitado por falta de contexto prévio.
3. **A dispersão da informação logística** — gera atrito antes e durante o evento e sobrecarrega a organização com dúvidas repetidas.