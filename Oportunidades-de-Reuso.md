# Análise de Oportunidades de Reuso
 
> **Disciplina:** Tópicos Avançados de Engenharia de Software (CC7532)
> **Entrega:** Lab 2 — Catálogo de Componentes / Identificação de oportunidades de reuso
 
---
 
## 1. Identificação do projeto
 
**Nome do Produto:** Evently — Gestão de Eventos Corporativos
 
**Integrantes:**
 
- Gabriel Afonso dos Santos
- Giovane Contreras Oba
- Gustavo Trovó Ramos de Souza
- Igor de Araujo Borges
### Descrição resumida do projeto
 
O Evently atua no domínio de eventos corporativos fechados, realizados por meio de convite nominal, sem venda de ingressos. A empresa organizadora emite os convites e, no momento em que o convidado confirma presença, o sistema libera automaticamente uma trilha de material preparatório sobre os temas do evento, além de um guia com cronograma, palestrantes, alimentação, rota de acesso, acessibilidade e disponibilidade de tomadas. No dia, a entrada e a saída são registradas por leitura de QR Code, permitindo apurar presença efetiva. Desistências podem ser formalizadas e o convite transferido a um substituto, evitando vagas ociosas.
 
**Principais funcionalidades:** cadastro e autenticação de usuários, emissão e rastreamento de convites, confirmação de presença, liberação e acesso à trilha de preparo, guia operacional do evento, registro de entrada e saída, gestão de desistência e transferência de convite e painel de acompanhamento.
 
---
 
## 2. Catálogo de Oportunidades de Reuso
 
| # | Necessidade do Sistema | O que pode ser reutilizado? | Nível de reuso | Estratégia de reuso | Decisão |
|:-:|---|---|---|---|---|
| 1 | Estrutura base da aplicação: interface web responsiva e exposição da API do sistema | Next.js (React + TypeScript) executando sobre Node.js | Aplicação | Framework | ✅ Reutilizar |
| 2 | Autenticação e controle de acesso por perfil de usuário | Supabase Auth | Componente | Serviço/API | ✅ Reutilizar |
| 3 | Envio de e-mails transacionais de convite, confirmação, lembrete e transferência | Resend, com React Email para os modelos de mensagem | Componente | Serviço/API | ✅ Reutilizar |
| 4 | Geração e leitura de QR Code para o registro de entrada e saída | Bibliotecas `qrcode` (geração) e `@zxing/library` (leitura pela câmera) | Objeto/função | Biblioteca | ✅ Reutilizar |
| 5 | Liberação da trilha de preparo na confirmação e cálculo do nível de preparo do participante | Não foi identificada solução equivalente: regra específica do domínio | Não se aplica | Não se aplica | 🔨 Desenvolver |
 
> **Nível de reuso:** aplicação, componente ou objeto/função.
> **Estratégia de reuso:** biblioteca, framework, componente, serviço/API ou arquitetura.
 
---
 
## 3. Análise e Justificativa das Decisões
 
### Oportunidade #1 — Estrutura base da aplicação
 
**Necessidade do sistema**
Disponibilizar uma aplicação web responsiva, acessível pelo link do convite, sem instalação, e expor a API que sustenta as operações do sistema: convites, confirmação de presença, trilha de preparo e registro de acesso.
 
**Solução candidata ao reuso**
Next.js (React + TypeScript), executando sobre Node.js. As páginas ficam no App Router e a API nas Route Handlers, dentro do mesmo projeto.
📖 Documentação: <https://nextjs.org/docs>
 
**Por que essa solução é adequada?**
O Next.js cobre frontend e backend em um único framework, o que dispensa um segundo framework de backend e mantém TypeScript como linguagem única do projeto. Como o convidado é um usuário eventual, que acessa uma ou duas vezes por evento a partir de um link de e-mail, a aplicação web sem instalação é o formato correto, e a renderização no servidor favorece o carregamento rápido nesse acesso pontual.
 
**Benefícios esperados**
Elimina a construção de roteamento, empacotamento, renderização e camada HTTP. Um único repositório e uma única linguagem no front e no back. Os SDKs do Supabase e do Resend são publicados em TypeScript, integrando-se diretamente.
 
**Critérios considerados**
 
- *Técnicos:* maturidade e adoção elevadas no mercado; documentação oficial extensa; comunidade ativa; compatibilidade tecnológica com as demais soluções escolhidas.
- *Arquiteturais:* redução expressiva de esforço; a arquitetura em camadas é preservada mantendo as regras de domínio em módulos próprios, fora das Route Handlers.
**Riscos ou limitações**
É o reuso de maior impacto arquitetural do projeto: trocar o Next.js implicaria reescrever a camada de apresentação e as rotas. As convenções do framework mudaram entre versões recentes, o que exige atenção ao seguir tutoriais antigos. O risco é atenuado mantendo o domínio isolado das rotas, de modo que as regras de negócio não dependam do framework.
 
**Decisão**
 
- [x] Reutilizar
- [ ] Desenvolver
**Justificativa da decisão**
Não faria sentido construir um framework web próprio. A solução é consolidada, o tempo do semestre é curto e a funcionalidade é comum a qualquer aplicação. A dependência criada é aceitável e, mantendo o domínio desacoplado das rotas, os componentes desenvolvidos permanecem reaproveitáveis mesmo em caso de troca de framework.
 
---
 
### Oportunidade #2 — Autenticação e controle de acesso
 
**Necessidade do sistema**
Autenticar cinco perfis distintos: organizador, convidado, gestor da empresa convidante, operador de portaria e palestrante, controlando o que cada um acessa. É preciso tratar login, sessão segura, recuperação de senha e o vínculo entre o convite recebido por e-mail e a criação da conta do convidado.
 
**Solução candidata ao reuso**
Supabase Auth, serviço de autenticação que implementa os padrões OAuth 2.0 e OpenID Connect e emite tokens JWT, com SDK oficial para Next.js.
📖 Documentação: <https://supabase.com/docs/guides/auth>
 
**Por que essa solução é adequada?**
Autenticação é funcionalidade comum a qualquer sistema e não constitui diferencial do Evently. O Supabase Auth entrega pronto login por e-mail e senha, recuperação de senha, sessão e expiração de token. É especialmente aderente ao projeto por oferecer login por link mágico enviado ao e-mail: como o convidado já entra no sistema a partir do link do convite, ele pode acessar sem criar senha. O controle por perfil é atendido pelos papéis registrados nos metadados do usuário.
 
**Benefícios esperados**
Remove do escopo da equipe todo o fluxo de armazenamento seguro de senhas, controle de sessão e expiração de acesso. Ganho de qualidade, por ser solução testada em larga escala, patamar de segurança que uma implementação própria dificilmente alcançaria para o tamanho do nosso projeto. Libera a equipe para concentrar esforço no núcleo do produto: convite, trilha de preparo e controle de presença.
 
**Critérios considerados**
 
- *Técnicos:* maturidade e adoção; documentação oficial com exemplos específicos para Next.js; comunidade ativa; compatibilidade tecnológica direta com o stack TypeScript.
- *Arquiteturais:* redução de esforço; baixo acoplamento, pois a comunicação se dá por tokens JWT segundo padrão aberto, e não pela implementação interna da ferramenta; substituição futura viável por Auth0 ou Clerk sem alteração no modelo de domínio.
**Riscos ou limitações**
Dependência de serviço externo: uma indisponibilidade do provedor impede o acesso de todos os usuários. Há risco de lock-in moderado caso o projeto passe a usar também o banco de dados e as políticas de segurança em linha do Supabase, ampliando a superfície de dependência. A customização das telas prontas é limitada, mas o risco é contornável porque o SDK permite construir a interface de login com componentes próprios.
 
**Decisão**
 
- [x] Reutilizar
- [ ] Desenvolver
**Justificativa da decisão**
Aplicando o quadro "desenvolver ou reutilizar": já existe solução adequada, o tempo é curto, a funcionalidade é comum, não há necessidade relevante de customização e a dependência é aceitável. Desenvolver autenticação do zero consumiria parte significativa do projeto em algo que não diferencia o produto e que teria segurança inferior à solução disponível.
 
---
 
### Oportunidade #3 — Envio de e-mails transacionais
 
**Necessidade do sistema**
Enviar os e-mails que sustentam a jornada do convidado: convite nominal com link de acesso, confirmação de presença, lembretes antes do evento e aviso de transferência de convite. O e-mail é o canal principal de entrada do convidado no sistema.
 
**Solução candidata ao reuso**
Resend, serviço de envio de e-mails transacionais com SDK oficial para Node.js e TypeScript, usado em conjunto com o React Email para a construção dos modelos de mensagem, tendo integração direta com o Supabase Auth.
📖 Documentação: <https://resend.com/docs>
 
**Por que essa solução é adequada?**
O que determina o sucesso do convite é a entregabilidade, se a mensagem chega à caixa de entrada ou à pasta de spam. Isso depende de reputação de IP e de autenticação de domínio por SPF e DKIM, infraestrutura que o serviço já oferece pronta e que seria inviável construir. O React Email permite escrever os modelos como componentes React, mantendo a mesma linguagem e o mesmo repositório do restante do projeto.
 
**Benefícios esperados**
Dispensa a montagem e a manutenção de um servidor de envio próprio. O painel do serviço registra o status de cada mensagem: enviada, entregue, aberta ou rejeitada, informação diretamente aproveitável pela funcionalidade de rastreamento de convites. Os modelos de e-mail ficam versionados junto do código, e não em um editor externo.
 
**Critérios considerados**
 
- *Técnicos:* compatibilidade tecnológica com o stack TypeScript; documentação objetiva e com exemplos para Next.js; comunidade em crescimento.
- *Arquiteturais:* baixo acoplamento, pois o envio fica encapsulado em um módulo de notificação com interface própria; substituição futura por SendGrid ou Amazon SES exigiria alterar apenas esse módulo, sem impacto no domínio.
**Riscos ou limitações**
Dependência de serviço externo e sujeição aos limites do plano gratuito, que pode ser insuficiente em testes com volume alto. É obrigatório verificar o domínio remetente: sem isso, as mensagens tendem a ser classificadas como spam. Trata-se de um serviço mais recente que os concorrentes, com histórico de mercado menor.
 
**Decisão**
 
- [x] Reutilizar
- [ ] Desenvolver
**Justificativa da decisão**
Envio de e-mail é funcionalidade comum e, no aspecto que realmente importa, entregabilidade, depende de infraestrutura de reputação que nenhuma implementação própria poderia reproduzir. Existe solução adequada, o tempo é curto e a dependência é aceitável, o que caracteriza um caso claro de reuso.
 
---
 
### Oportunidade #4 — Geração e leitura de QR Code
 
**Necessidade do sistema**
Gerar um código único vinculado a cada confirmação de presença e lê-lo na portaria, pela câmera de um dispositivo móvel, no momento do registro de entrada e de saída do participante.
 
**Solução candidata ao reuso**
Duas bibliotecas: `qrcode`, para a geração do código no servidor, e `@zxing/library`, porta em TypeScript do projeto ZXing, para a leitura pela câmera no navegador.
📖 Documentação: <https://github.com/soldair/node-qrcode> · <https://github.com/zxing-js/library>
 
**Por que essa solução é adequada?**
A codificação de QR Code é padronizada pela norma ISO/IEC 18004 e não contém nada específico do domínio de eventos: o sistema apenas precisa que um identificador seja codificado e depois lido corretamente. A leitura pelo ZXing funciona dentro do navegador, o que permite operar o credenciamento em qualquer celular com câmera, sem exigir a instalação de um aplicativo pela equipe de portaria.
 
**Benefícios esperados**
Substitui a implementação de um algoritmo de codificação e de processamento de imagem por chamadas de função. Ambas as bibliotecas são gratuitas, maduras e amplamente utilizadas. A operação no navegador elimina a necessidade de desenvolver um aplicativo nativo, o que sozinho já inviabilizaria a funcionalidade no prazo do semestre.
 
**Critérios considerados**
 
- *Técnicos:* maturidade das bibliotecas e disponibilidade em TypeScript; documentação suficiente e exemplos de uso abundantes.
- *Arquiteturais:* é o reuso de menor granularidade e menor impacto arquitetural do projeto — reuso de objeto/função por meio de biblioteca; o baixo acoplamento é garantido encapsulando as chamadas em um módulo próprio, o que torna a substituição praticamente trivial.
**Riscos ou limitações**
A leitura pela câmera exige conexão HTTPS e permissão explícita do usuário no navegador, o que precisa ser previsto na operação da portaria. A porta em TypeScript do ZXing tem ritmo de manutenção mais lento que o projeto original em Java; caso isso se torne um problema, a biblioteca `qr-scanner` é alternativa direta.
 
**Decisão**
 
- [x] Reutilizar
- [ ] Desenvolver
**Justificativa da decisão**
Trata-se de um algoritmo padronizado, comum e sem relação com as regras do domínio. Já existe solução adequada e madura, o esforço de implementação própria seria alto e o benefício, nulo. A dependência é mínima, porque bibliotecas são incorporadas ao próprio código e não dependem de disponibilidade de terceiros em tempo de execução.
 
---
 
### Oportunidade #5 — Trilha de preparo e nível de preparo do participante
 
**Necessidade do sistema**
Liberar automaticamente a trilha de material preparatório no momento em que o convidado confirma presença e, a partir daí, registrar o consumo de cada item para calcular o nível de preparo individual do participante e o nível agregado do público do evento.
 
**Solução candidata ao reuso**
Nenhuma solução equivalente foi identificada. Foram avaliadas duas categorias: plataformas de ensino, como Moodle e Google Classroom, que resolvem trilha e progresso mas desconhecem convite e presença; e plataformas de eventos, como Sympla e Eventbrite, que resolvem inscrição e credenciamento mas não oferecem preparo de conteúdo.
 
**Por que essa solução é adequada?**
As soluções avaliadas cobrem partes isoladas do problema, mas nenhuma cobre o vínculo entre confirmação de presença, liberação de conteúdo e acompanhamento de progresso, que é justamente o diferencial do produto. Integrar um ambiente de ensino completo apenas para calcular um percentual de consumo traria acoplamento e peso arquitetural desproporcionais à simplicidade da regra, além de obrigar o sistema a manter dois cadastros de usuário sincronizados.
 
**Benefícios esperados**
Como a decisão foi desenvolver, o ganho está no controle total sobre a regra: o cálculo do nível de preparo pode ser isolado em um componente próprio, sem dependência externa e sem acoplamento a plataformas de terceiros.
 
**Critérios considerados**
 
- *Técnicos:* inexistência de solução adequada, já que nenhuma alternativa cobre a necessidade sem adaptação profunda; integrar um ambiente de ensino externo exigiria sincronizar cadastros e comprometeria a coesão do sistema.
- *Arquiteturais:* alta necessidade de customização, por se tratar de regra específica do domínio e sujeita a evolução ao longo do semestre; e a conveniência de manter sob controle interno a funcionalidade que constitui o diferencial do produto.
**Riscos ou limitações**
O esforço de implementação e de teste é integralmente assumido pela equipe. Há risco de subestimar a complexidade do acompanhamento de progresso, que envolve situações como consumo parcial de um item, retomada de leitura e itens de formatos distintos com pesos diferentes no cálculo. Como não existe solução externa de apoio, qualquer erro na regra é de responsabilidade exclusiva do grupo.
 
**Decisão**
 
- [ ] Reutilizar
- [x] Desenvolver
**Justificativa da decisão**
Aplicando as mesmas perguntas do quadro, o cenário se inverte: não existe solução adequada, a funcionalidade não é comum e a necessidade de customização é alta. Além disso, é o diferencial competitivo do produto, o elemento que distingue o Evently das plataformas de eventos existentes. Reutilizar uma solução externa aqui significaria abrir mão de controle sobre a principal regra de negócio do sistema. A decisão confirma que reuso é uma decisão de projeto, e não uma regra aplicada indistintamente.
 
---
 
## 4. Síntese das Decisões
 
### Principais oportunidades de reuso
 
As oportunidades de reuso mais relevantes identificadas para o Evently, em ordem de impacto sobre o esforço da equipe, são:
 
1. **Estrutura base da aplicação (Next.js).** É o reuso de maior alcance arquitetural: define a organização do sistema, o roteamento e a forma como os serviços serão expostos nas próximas etapas da disciplina. Também permite manter TypeScript como linguagem única no front e no back.
2. **Autenticação e controle de acesso (Supabase Auth).** É o de maior impacto imediato sobre o esforço: remove do escopo todo o desenvolvimento de login, perfis e segurança de sessão, aderente ao fluxo de convite do produto.
3. **Envio de e-mails transacionais (Resend).** O convite por e-mail é o canal principal de entrada do convidado. Reutilizar um serviço especializado garante entregabilidade, algo que uma implementação própria não alcançaria, e ainda fornece o status de entrega usado no rastreamento de convites.
4. **Geração e leitura de QR Code (`qrcode` e `@zxing/library`).** Reuso de menor granularidade e menor impacto arquitetural, porém de aplicação direta: substitui um algoritmo padronizado por chamadas de biblioteca e permite operar o credenciamento pelo navegador, sem aplicativo nativo.
### Contraponto
 
A liberação da trilha de preparo e o cálculo do nível de preparo do participante foram mantidos como desenvolvimento próprio. São a regra de negócio que distingue o produto das plataformas de eventos existentes, e nenhuma solução de mercado a cobre sem adaptação profunda. O grupo entende, portanto, que o reuso foi aplicado nas funcionalidades comuns e de apoio, preservando o esforço de desenvolvimento para o núcleo do domínio.