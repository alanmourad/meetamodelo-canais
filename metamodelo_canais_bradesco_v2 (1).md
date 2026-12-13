# Metamodelo de Canais: conceitos, mapeamento e cenários (Bradesco) · v2

> **Premissa de trabalho:** a estrutura interna do Bradesco não é pública. Todos os exemplos são **ilustrativos**, construídos a partir de padrões de mercado e do ecossistema conhecido do banco. Devem ser validados com arquitetura, produto e sustentação antes de servirem como referência oficial.
>
> **Siglas adotadas:** **SN** = Serviço de Negócio (*Business Service*). **Oferta** = Oferta de Serviço (*Service Offering*). Se a sigla SN tiver outro significado na sua organização, basta substituir nos exemplos.
>
> **Eixo de exemplos desta versão:** o **login** (autenticação do usuário) aparece como fio condutor em todas as seções, para mostrar o modelo aplicado a um caso concreto e recorrente.

---

## Sumário

1. Por que este documento existe
2. Conceitos fundamentais
3. Taxonomia de nomenclatura
4. Metamodelo de canais
5. Diagramas de referência
6. Exemplo guia: login
7. Mapeamento Bradesco
8. Reuso de SN e ofertas entre canais
9. Análise de impacto
10. Cenários de teste de mesa no ServiceNow
11. Tratamento de duplicidades no nível de SN
12. Serviços técnicos que sustentam os SN
13. Próximos passos
14. Glossário rápido

---

## 1. Por que este documento existe

Quando canais, serviços e aplicações são nomeados sem critério, a mesma coisa aparece com nomes diferentes em cada time:

- o incidente é aberto contra "App Bradesco", mas a falha está no motor de autenticação;
- a GMUD descreve uma mudança em "Next", mas afeta a base de identidade compartilhada;
- o time de sustentação de cartões descobre, na madrugada, que também responde por uma oferta de Open Finance.

O metamodelo organiza essas dimensões para que cada elemento tenha **um lugar único**, **um nome padronizado** e **relações explícitas**. Isso permite responder: *se eu alterar este serviço, quais canais e quais equipes são afetados?*

---

## 2. Conceitos fundamentais

A cadeia completa, do cliente até os dados:

```
Cliente / Parceiro / Sistema
        │
        ▼
     CANAL                 → por onde o acesso acontece (app, web, agência, API)
        │
        ▼
  OFERTA DE SERVIÇO        → o que o canal expõe a um público, com qualificador
        │
        ▼
 SERVIÇO DE NEGÓCIO (SN)   → a capacidade de negócio, sem canal
        │
        ▼
 BUSINESS APPLICATION      → o software que executa a regra e guarda os dados
        │
        ▼
  INFRAESTRUTURA / DADOS
```

### 2.1 Canal

**Definição:** ponto de contato pelo qual pessoas, sistemas ou parceiros acessam os serviços.
**Pergunta que responde:** *por onde o cliente chega?*

- não contém regra de negócio;
- tem experiência, autenticação e perfil de risco próprios;
- pode ser de autoatendimento, assistido ou de integração.

**Exemplos:** App Bradesco, Internet banking PF, Net Empresa, agência, central telefônica, WhatsApp, API Open Finance.

### 2.2 Business application

**Definição:** software que implementa uma capacidade de negócio, com regras, dados e ciclo de vida próprios.
**Pergunta que responde:** *o que o sistema faz e onde a regra vive?*

**Exemplos:** sistema de conta corrente, motor de Pix, motor de crédito, sistema de cartões, prevenção a fraudes, serviço de identidade.

### 2.3 Serviço de Negócio (SN)

**Definição:** capacidade de negócio oferecida à organização, **independente de canal**. É a unidade que se reutiliza.
**Pergunta que responde:** *o que o negócio entrega?*

- é definido por verbo e objeto (ex.: *Transferir valores*);
- é a unidade de reuso entre canais;
- é sustentado por uma ou mais business applications;
- tem um responsável de negócio e um time de sustentação.

### 2.4 Oferta de Serviço

**Definição:** forma como um SN é **exposto a um público específico, por meio de canais, com qualificadores de contexto**.
**Pergunta que responde:** *o que o cliente X pode fazer, em qual condição, por qual canal?*

- é definida por verbo, objeto e qualificador (ex.: *Transferir valores via Pix para PJ*);
- herda a lógica do SN e acrescenta público, limites, regras de exposição e canal;
- é o item que aparece no catálogo e que cliente, parceiro e gestor de produto enxergam.

### 2.5 SN versus oferta: exemplo de transferência

| Elemento | Exemplo | O que muda |
|---|---|---|
| SN | *Transferir valores* | Nada. É a capacidade base. |
| Oferta A | *Transferir valores via Pix para PF* | Público PF, limite padrão, canal app |
| Oferta B | *Transferir valores via TED para PJ* | Público PJ, alçada, canal Net Empresa |
| Oferta C | *Transferir valores via Pix noturno para PF* | Janela de horário, limite reduzido, biometria |

As três ofertas **reusam o mesmo SN**. Uma mudança no SN afeta todas elas. Uma mudança na oferta C afeta só essa.

---

## 3. Taxonomia de nomenclatura

### 3.1 Regras

| Tipo | Padrão | Correto | Incorreto |
|---|---|---|---|
| **SN** | verbo + objeto | *Autenticar usuário* | *Login Mobile* (canal no nome) |
| **Oferta** | verbo + objeto + qualificador | *Autenticar cliente PF por biometria no app* | *Login PF* (sem verbo claro, sem qualificador de fator) |
| **Canal** | marca · plataforma · público | *Bradesco Mobile PF* | *App novo do cliente* |
| **Business application** | substantivo do sistema | *Serviço de identidade Bradesco* | *Login* (ambíguo, serve para canal e sistema) |

### 3.2 Por que verbo + objeto no SN

O verbo torna o serviço **acionável**. "Login" descreve um evento, enquanto "Autenticar usuário" descreve algo que pode ser medido, aprovado, falhar e ter SLA.

### 3.3 Por que o qualificador na oferta

O qualificador diferencia duas ofertas do mesmo SN. Deve ser **curto e fechado**. Qualificadores sugeridos:

- **Público:** PF, PJ, Parceiro
- **Canal de exposição:** no app, na web, na agência, via API
- **Fator de autenticação:** por biometria, por senha e token, por certificado digital, via OAuth
- **Condição:** noturno, pré-aprovado, com perfis de poderes

Evite qualificadores livres como "novo", "melhorado" ou "versão 2".

### 3.4 Canal não é oferta

"Bradesco Mobile PF" é canal. "Autenticar cliente PF por biometria no app" é oferta. O canal é a **porta**, e a oferta é **o que passa pela porta**.

---

## 4. Metamodelo de canais

### 4.1 Entidades

| Entidade | Descrição | Exemplos |
|---|---|---|
| **Marca** | Quem oferece o serviço | Bradesco, Next |
| **Plataforma** | Tecnologia de entrega | Mobile, Web, ATM, Telefone, API |
| **Público** | Segmento que usa | PF, PJ, Parceiro |
| **Canal** | Ponto de acesso | Bradesco Mobile PF |
| **SN** | Capacidade reutilizável | Autenticar usuário |
| **Oferta** | SN exposto a um público por canal | Autenticar cliente PF por biometria no app |
| **Business application** | Software que executa a regra | Serviço de identidade Bradesco |
| **Time de sustentação** | Responsável operacional | Sustentação Identidade |

### 4.2 Relações

| Relação | Cardinalidade | Significado |
|---|---|---|
| Canal → Marca | N:1 | Todo canal pertence a uma marca |
| Canal → Plataforma | N:1 | Todo canal tem uma plataforma |
| Canal → Público | N:1 | Todo canal atende um público principal |
| Canal ↔ Oferta | N:N | Um canal expõe várias ofertas; uma oferta pode estar em vários canais |
| Oferta → SN | N:1 | Toda oferta realiza um SN |
| SN ↔ Business application | N:N | Um SN usa várias aplicações; uma aplicação sustenta vários SN |
| SN → Time de sustentação | N:1 | Cada SN tem um time responsável |
| Oferta → Time de sustentação | N:1 | Cada oferta tem um time responsável pela exposição |

### 4.3 Regra de ouro

> **O SN é reutilizável entre canais. A oferta é específica de público e canal. O canal não guarda regra de negócio.**

Se uma regra precisa mudar em vários canais ao mesmo tempo, ela provavelmente está no lugar errado.

---

## 5. Diagramas de referência

### 5.1 Visão em camadas

```mermaid
flowchart TB
    subgraph Canais
        C1[Bradesco Mobile PF]
        C2[Bradesco Web PF]
        C3[Bradesco Web PJ - Net Empresa]
        C4[Next Mobile]
        C5[API Open Finance]
    end

    subgraph Ofertas
        O1[Autenticar cliente PF por biometria no app]
        O2[Autenticar cliente PF por senha e token na web]
        O3[Autenticar usuário PJ com certificado]
        O4[Autenticar cliente Next por senha e biometria]
        O5[Autenticar consentimento de parceiro via OAuth]
        O6[Transferir valores via Pix para PF]
    end

    subgraph SN[Serviços de Negócio]
        S1[Autenticar usuário]
        S2[Transferir valores]
    end

    subgraph BA[Business Applications]
        B1[Serviço de identidade Bradesco]
        B2[Serviço de identidade Next]
        B3[Provedor OAuth de parceiros]
        B4[Prevenção a fraudes]
        B5[Motor de Pix]
    end

    C1 --> O1
    C1 --> O6
    C2 --> O2
    C3 --> O3
    C4 --> O4
    C5 --> O5

    O1 --> S1
    O2 --> S1
    O3 --> S1
    O4 --> S1
    O5 --> S1
    O6 --> S2

    S1 --> B1
    S1 --> B2
    S1 --> B3
    S2 --> B4
    S2 --> B5
```

**Como ler:** o cliente entra por um canal, escolhe uma oferta, que realiza um SN, que é sustentado por uma ou mais aplicações. Todas as cinco ofertas de autenticação apontam para **um único SN**: `Autenticar usuário`. É esse o ponto de reuso.

### 5.2 Reuso: um SN, vários canais

```mermaid
flowchart LR
    A[Bradesco Mobile PF] --> X((Autenticar usuário))
    B[Bradesco Web PF] --> X
    C[Bradesco Web PJ] --> X
    D[Next Mobile] --> X
    E[API Open Finance] --> X
    X --> F[Serviço de identidade Bradesco]
    X --> G[Serviço de identidade Next]
    X --> H[Prevenção a fraudes]
```

### 5.3 Metamodelo (entidade-relacionamento)

```mermaid
erDiagram
    MARCA ||--o{ CANAL : oferece
    PLATAFORMA ||--o{ CANAL : entrega
    PUBLICO ||--o{ CANAL : atende
    CANAL }o--o{ OFERTA : expoe
    OFERTA }o--|| SN : realiza
    SN }o--o{ BUSINESS_APPLICATION : sustentado_por
    SN }o--|| TIME_SUSTENTACAO : responsavel
    OFERTA }o--|| TIME_SUSTENTACAO : responsavel
    OFERTA }o--|| PUBLICO : destina_a
```

### 5.4 Versão textual

```
MARCA ──< CANAL >── PLATAFORMA
            │
            ├──── PÚBLICO
            │
            >─< OFERTA >──── PÚBLICO (destino)
                 │
                 ▼
              SN (Serviço de Negócio)
                 │
                 ├──>─< BUSINESS APPLICATION
                 │
                 └──> TIME DE SUSTENTAÇÃO (SN)

OFERTA ──> TIME DE SUSTENTAÇÃO (oferta)
```

---

## 6. Exemplo guia: login

Esta seção aplica o modelo de ponta a ponta ao login, que é o caso mais recorrente e o que mais gera duplicidade.

### 6.1 Por que o login é o caso ideal para o modelo

- aparece em **todos os canais**, o que torna o reuso visível;
- é um **pré-requisito** de quase todas as outras ofertas;
- muda com frequência (novo fator, nova regra de sessão, nova biometria), por isso o impacto precisa ser calculado;
- é onde a duplicidade de nomes é mais comum.

### 6.2 Decomposição do login

| Camada | Elemento | Observação |
|---|---|---|
| Cliente | Pessoa física com conta no Bradesco | Público PF |
| Canal | Bradesco Mobile PF | Autoatendimento |
| Oferta | Autenticar cliente PF por biometria no app | Qualificador: biometria, app |
| SN | Autenticar usuário | Reutilizado por todos os canais |
| Business applications | Serviço de identidade Bradesco, Prevenção a fraudes (sinal de sessão) | Cadeia de execução |
| Sustentação do SN | Sustentação Identidade | Responde pela regra de autenticação |
| Sustentação da oferta | Sustentação Canais Digitais PF | Responde pela experiência e pelo fator no app |

### 6.3 Ofertas de login (ilustrativo)

| Oferta | Público | Canal | Fator de autenticação | Time da oferta |
|---|---|---|---|---|
| Autenticar cliente PF por biometria no app | PF | Bradesco Mobile PF | biometria facial ou digital | Sustentação Canais Digitais PF |
| Autenticar cliente PF por senha e token na web | PF | Bradesco Web PF | senha + token | Sustentação Canais Digitais PF |
| Autenticar usuário PJ com certificado e perfis de poderes | PJ | Bradesco Web PJ (Net Empresa) | certificado digital + perfis | Sustentação Canais PJ |
| Autenticar cliente Next por senha e biometria | PF | Next Mobile, Next Web | senha + biometria | Sustentação Next |
| Autenticar consentimento de parceiro via OAuth | Parceiro | API Open Finance | consentimento OAuth | Sustentação Canais Parceiros |

### 6.4 Business applications de identidade (ilustrativo)

| Business application | Responsabilidade | Time de sustentação |
|---|---|---|
| Serviço de identidade Bradesco | Verificação de credenciais, biometria e token para clientes Bradesco | Sustentação Identidade |
| Serviço de identidade Next | Mesma capacidade, com provedor próprio do Next | Sustentação Next |
| Provedor OAuth de parceiros | Emissão e validação de consentimento para Open Finance | Sustentação Canais Parceiros |
| Gestão de credenciais | Troca de senha, cadastro de biometria e de token | Sustentação Identidade |

Note que **Gestão de credenciais** é outra business application, e não parte do SN `Autenticar usuário`. Ela sustenta um SN diferente (`Gerenciar credenciais`, ver seção 11.5).

### 6.5 Fluxo de login com as camadas

```mermaid
sequenceDiagram
    actor Cliente
    participant Canal as Bradesco Mobile PF
    participant Oferta as Oferta: autenticar por biometria
    participant SN as SN: Autenticar usuário
    participant ID as Serviço de identidade Bradesco
    participant Fraude as Prevenção a fraudes

    Cliente->>Canal: Toca em "Entrar"
    Canal->>Oferta: Solicita autenticação por biometria
    Oferta->>SN: Executa a capacidade
    SN->>ID: Valida credencial e biometria
    ID-->>SN: Identidade confirmada
    SN->>Fraude: Avalia risco da sessão
    Fraude-->>SN: Risco baixo
    SN-->>Canal: Sessão com nível de confiança alto
    Canal-->>Cliente: Acesso liberado
```

**Leitura:** o canal apenas apresenta e coleta. A decisão sobre a identidade acontece no SN e na aplicação. Se o banco trocar o provedor de biometria, o canal não muda; muda a aplicação e, possivelmente, a oferta.

### 6.6 Como o mesmo SN atende PF, PJ e parceiros

| Dimensão | Mobile PF | Web PJ | Open Finance |
|---|---|---|---|
| Quem é o usuário | Pessoa física | Pessoa jurídica (representantes) | Aplicativo de terceiro, em nome do cliente |
| Fator principal | Biometria | Certificado digital | Consentimento OAuth |
| Regra adicional | Sessão de até X minutos | Perfis de poderes e alçada | Escopo e prazo do consentimento |
| O que é igual | Verificar identidade, emitir nível de confiança, registrar tentativa | Idem | Idem |

A coluna "o que é igual" é a razão para existir um único SN.

---

## 7. Mapeamento Bradesco

### 7.1 Business applications (ilustrativo)

| Business application | Responsabilidade | Time de sustentação |
|---|---|---|
| Serviço de identidade Bradesco | Autenticação de clientes Bradesco | Sustentação Identidade |
| Serviço de identidade Next | Autenticação de clientes Next | Sustentação Next |
| Provedor OAuth de parceiros | Consentimentos Open Finance | Sustentação Canais Parceiros |
| Sistema de conta corrente | Saldo, extrato, lançamentos | Sustentação Conta Corrente |
| Motor de Pix | Chaves, QR Code, liquidação | Sustentação Pagamentos |
| Motor de crédito | Análise, limite, aprovação | Sustentação Crédito |
| Sistema de cartões | Bloqueio, limite, contestação | Sustentação Cartões |
| Prevenção a fraudes | Score e bloqueio em tempo real | Sustentação Risco e Fraude |

### 7.2 Serviços de negócio (SN)

| SN | Business applications | Time de sustentação do SN |
|---|---|---|
| Autenticar usuário | Serviço de identidade Bradesco, Serviço de identidade Next, Provedor OAuth de parceiros | Sustentação Identidade |
| Gerenciar credenciais | Gestão de credenciais | Sustentação Identidade |
| Consultar saldo | Sistema de conta corrente | Sustentação Conta Corrente |
| Transferir valores | Motor de Pix, Prevenção a fraudes, Sistema de conta corrente | Sustentação Pagamentos |
| Bloquear cartão | Sistema de cartões | Sustentação Cartões |
| Contestar compra | Sistema de cartões, Prevenção a fraudes | Sustentação Cartões |
| Solicitar crédito | Motor de crédito, Prevenção a fraudes | Sustentação Crédito |

### 7.3 Ofertas de serviço (ilustrativo)

| Oferta | SN realizado | Público | Canais de exposição | Time da oferta |
|---|---|---|---|---|
| Autenticar cliente PF por biometria no app | Autenticar usuário | PF | Mobile PF | Sustentação Canais Digitais PF |
| Autenticar cliente PF por senha e token na web | Autenticar usuário | PF | Web PF | Sustentação Canais Digitais PF |
| Autenticar usuário PJ com certificado | Autenticar usuário | PJ | Web PJ | Sustentação Canais PJ |
| Autenticar cliente Next por senha e biometria | Autenticar usuário | PF | Next Mobile, Next Web | Sustentação Next |
| Autenticar consentimento de parceiro via OAuth | Autenticar usuário | Parceiro | API Open Finance | Sustentação Canais Parceiros |
| Consultar saldo de conta corrente PF | Consultar saldo | PF | Mobile PF, Web PF, Agência | Sustentação Canais Digitais PF |
| Transferir valores via Pix para PF | Transferir valores | PF | Mobile PF, Web PF, Next Mobile | Sustentação Canais Digitais PF |
| Transferir valores via TED para PJ | Transferir valores | PJ | Web PJ, Agência | Sustentação Canais PJ |
| Transferir valores via Pix noturno para PF | Transferir valores | PF | Mobile PF (com biometria) | Sustentação Canais Digitais PF |
| Bloquear cartão de crédito PF | Bloquear cartão | PF | Mobile PF, Central, Chatbot | Sustentação Canais Digitais PF |

### 7.4 Matriz canal × oferta (recorte)

| Oferta | Mobile PF | Web PF | Web PJ | Next Mobile | Agência | API Open Finance |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Autenticar por biometria no app | ✔ | | | | | |
| Autenticar por senha e token na web | | ✔ | | | | |
| Autenticar usuário PJ com certificado | | | ✔ | | | |
| Autenticar cliente Next | | | | ✔ | | |
| Autenticar consentimento via OAuth | | | | | | ✔ |
| Transferir via Pix PF | ✔ | ✔ | | ✔ | | ✔ |
| Transferir via TED PJ | | | ✔ | | ✔ | |

**Leitura:** a linha "Transferir via Pix PF" mostra o reuso de transferência. As linhas de autenticação mostram que cada canal tem a sua oferta, mas todas realizam o mesmo SN.

---

## 8. Reuso de SN e ofertas entre canais

### 8.1 Princípio

Um SN é **implementado uma vez** e **exposto N vezes**. Uma oferta é **configurada por canal**, e não reescrita.

### 8.2 Exemplo de reuso no login

O SN `Autenticar usuário` é reutilizado por:

- **Mobile PF**: oferta de biometria no app;
- **Web PF**: oferta de senha e token;
- **Web PJ**: oferta de certificado digital com perfis de poderes;
- **Next Mobile e Web**: oferta própria, com o provedor de identidade do Next;
- **API Open Finance**: oferta de consentimento OAuth para parceiros.

### 8.3 Antipadrão: lógica de login em cada canal

❌ **Errado:** o time do Mobile implementa sua própria regra de bloqueio após três tentativas, e o time da Web implementa outra.

✅ **Certo:** a regra de bloqueio fica no SN `Autenticar usuário`, e cada canal apenas apresenta o resultado.

### 8.4 Quando criar uma nova oferta

Crie nova oferta quando **pelo menos um** destes critérios mudar:

- público-alvo;
- fator de autenticação;
- regra de exposição (horário, limite, pré-requisito);
- equipe responsável pela exposição.

Não crie oferta nova apenas porque a tela é diferente. Isso é papel do canal.

---

## 9. Análise de impacto

A análise de impacto responde: **"se eu mudar X, o que mais muda?"**. Os casos abaixo usam login como exemplo principal e outros SN como contraste.

### 9.1 Caso A: mudança em SN (login)

**Mudança proposta:** exigir um segundo fator (token) na autenticação para todos os clientes com operação de transferência no mesmo dia do login.

| Nível | Impactado | Tipo de impacto |
|---|---|---|
| SN | Autenticar usuário | Alteração direta |
| Business applications | Serviço de identidade Bradesco, Serviço de identidade Next | Nova regra de fator |
| Ofertas | Todas as cinco ofertas de autenticação | Herdam a mudança |
| Ofertas dependentes | Transferir via Pix PF, Transferir via TED PJ, Consultar saldo | Dependem de sessão autenticada |
| Canais | Mobile PF, Web PF, Web PJ, Next Mobile, API Open Finance | Nova etapa de desafio na jornada |
| Times | Sustentação Identidade (SN), Sustentação Canais Digitais PF, Canais PJ, Next, Canais Parceiros | Precisam ser comunicados e aprovar |
| Operação | GMUD obrigatória, com plano de rollback | Janela e critério de reversão |

**Risco:** alto. Afeta praticamente todos os canais e ofertas do banco.
**Recomendação:** liberar por oferta, começando pelo Mobile PF, com indicador de taxa de desafio e de abandono.

### 9.2 Caso B: mudança em oferta (login)

**Mudança proposta:** reduzir o tempo de sessão do app de 30 para 10 minutos, apenas para a oferta *Autenticar cliente PF por biometria no app*.

| Nível | Impactado | Tipo de impacto |
|---|---|---|
| SN | Autenticar usuário | Nenhum |
| Business applications | Serviço de identidade Bradesco (parâmetro de sessão) | Configuração |
| Ofertas | Apenas a oferta de biometria no app | Alteração direta |
| Canais | Mobile PF | Comportamento de reautenticação |
| Times | Sustentação Canais Digitais PF, Sustentação Identidade (apenas o parâmetro) | Comunicação |
| Operação | Mudança de parâmetro, conforme política | Sem GMUD completa, se houver política de parâmetro |

**Risco:** baixo a médio.
**Observação:** a oferta é o lugar certo para variações de experiência e de sessão por canal.

### 9.3 Caso C: mudança em canal (login)

**Mudança proposta:** redesenhar a tela de entrada do Bradesco Mobile PF, com novo layout para o botão de biometria.

| Nível | Impactado | Tipo de impacto |
|---|---|---|
| SN | Nenhum | Nenhum |
| Business applications | Nenhuma | Nenhum |
| Ofertas | Autenticar por biometria no app, Consultar saldo PF, Transferir via Pix PF (todas expostas no Mobile PF) | Apresentação, não regra |
| Canais | Mobile PF | Alteração direta |
| Times | Sustentação Canais Digitais PF | Responsável |
| Operação | Mudança de canal, com teste de regressão da jornada de login | Sem GMUD de core |

**Risco:** médio na experiência, baixo na regra.
**Observação:** se o redesenho exigisse mudar a regra de autenticação, o desenho estaria errado.

### 9.4 Caso D: mudança em SN não relacionada a login (contraste)

**Mudança proposta:** incluir validação antifraude adicional em *Transferir valores*.

| Nível | Impactado | Tipo de impacto |
|---|---|---|
| SN | Transferir valores | Alteração direta |
| Ofertas | Pix PF, TED PJ, Pix noturno PF | Herdam a mudança |
| Business applications | Prevenção a fraudes, Motor de Pix | Nova chamada e ajuste de regra |
| Times | Sustentação Pagamentos (SN), Risco e Fraude, Canais Digitais PF, Canais PJ | Comunicação e aprovação |

**Risco:** alto, como o caso A. A análise de impacto é a mesma; só muda o conjunto de elementos afetados.

### 9.5 Tabela-resumo

| Tipo de mudança | Escopo | Risco | GMUD | Times envolvidos |
|---|---|---|---|---|
| SN de login (caso A) | Amplo (todos os canais) | Alto | Sim | Muitos |
| Oferta de login (caso B) | Restrito (canal e público) | Baixo a médio | Conforme política | Poucos |
| Canal de login (caso C) | Apresentação | Médio | Conforme política | Um ou dois |
| SN de transferência (caso D) | Amplo | Alto | Sim | Muitos |

---

## 10. Cenários de teste de mesa no ServiceNow

### 10.1 Objetivo

Validar, em mesa e sem impacto em produção, se o modelo funciona nos processos do ServiceNow: **incidentes**, **GMUD (change)** e **modernização do catálogo**.

### 10.2 Premissas de configuração

Os nomes de tabelas dependem da versão e da customização da instância. Referência conceitual:

| Conceito do metamodelo | Referência no ServiceNow (validar na instância) |
|---|---|
| SN | Business Service (CMDB) |
| Oferta | Service Offering (catálogo de serviços) |
| Business application | Application Service ou CI de aplicação |
| Canal | CI de canal ou item de configuração customizado |
| Time de sustentação | Grupo de atribuição (*Assignment Group*) |

**Relacionamentos esperados:** Oferta → SN (*uses*), SN → Business application (*depends on*), Canal → Oferta (*provides*), SN e Oferta → Grupo de sustentação (*owned by* / *supported by*).

### 10.3 Cenário 1: abertura de incidente de login

**Objetivo:** validar que um incidente de login é associado à oferta, ao SN e ao time correto.

**Contexto:** cliente PF relata que não consegue entrar no app com biometria, mas consegue com senha na web.

| # | Passo | Responsável no teste | Resultado esperado |
|---|---|---|---|
| 1 | Registrar o relato pelo canal Bradesco Mobile PF | Central de atendimento | Incidente criado com canal informado |
| 2 | Identificar a oferta afetada | Analista de triagem | Oferta: *Autenticar cliente PF por biometria no app* |
| 3 | Vincular a oferta ao campo de serviço afetado | Analista de triagem | Relacionamento oferta → incidente |
| 4 | Identificar o SN por relacionamento | Sistema (regra de CMDB) | SN: *Autenticar usuário* sugerido |
| 5 | Verificar business applications impactadas | Sistema | Serviço de identidade Bradesco listado |
| 6 | Verificar se a web está afetada | Analista | Oferta de senha e token na web sem falha; isola o problema à oferta de biometria |
| 7 | Atribuir ao grupo correto | Sistema (roteamento) | Grupo primário: *Sustentação Identidade* |
| 8 | Replicar para o grupo da oferta | Analista | Cópia: *Sustentação Canais Digitais PF* |

**Times de sustentação:**

| Nível | Time | Papel |
|---|---|---|
| SN | Sustentação Identidade | Responde pela regra e pelo serviço de identidade |
| Oferta | Sustentação Canais Digitais PF | Responde pela exposição e pelo fluxo de biometria no app |
| Fraude | Sustentação Risco e Fraude | Consultado se houver bloqueio indevido |

**Critérios de aceitação:** incidente vinculado a canal, oferta, SN e aplicação; grupo primário do SN; cópia para o grupo da oferta; nenhum campo de serviço em branco.

**Variação 1A:** o incidente é aberto pelo time, sem passar pela central. Canal preenchido como "Interno".
**Variação 1B:** o incidente afeta Mobile PF e Web PF ao mesmo tempo. Resultado: um único incidente com dois canais, e não dois incidentes duplicados.

### 10.4 Cenário 2: abertura de GMUD de login

**Objetivo:** validar que uma mudança no SN `Autenticar usuário` gera análise de impacto completa e aprovações corretas.

**Contexto:** caso A (segundo fator para transferências no mesmo dia).

| # | Passo | Responsável no teste | Resultado esperado |
|---|---|---|---|
| 1 | Abrir a GMUD e informar o SN alterado | Gestor de mudança | SN: *Autenticar usuário* |
| 2 | Informar o tipo de mudança | Gestor de mudança | Tipo: Normal (altera regra de acesso) |
| 3 | Sistema calcula impacto pelas ofertas | Sistema | Cinco ofertas de autenticação e as dependentes |
| 4 | Sistema calcula impacto pelos canais | Sistema | Mobile PF, Web PF, Web PJ, Next Mobile, API Open Finance |
| 5 | Sistema calcula impacto pelas business applications | Sistema | Serviço de identidade Bradesco, Serviço de identidade Next, Provedor OAuth |
| 6 | Sistema sugere grupos a consultar | Sistema | Identidade, Canais Digitais PF, Canais PJ, Next, Canais Parceiros, Risco e Fraude |
| 7 | Coletar aprovações | Gestor de mudança | Aprovações dos grupos listados |
| 8 | Validar plano de rollback | Gestor de mudança | Plano vinculado, com critério de reversão |
| 9 | Validar janela | Sistema | Fora do pico e sem colisão com GMUDs de SN relacionados |
| 10 | Fechar com pós-implantação | Gestor de mudança | Validação de jornada em cada canal |

**Critérios de aceitação:** todas as ofertas e canais aparecem na análise; nenhum grupo impactado fica sem aprovação; GMUD não aprovada sem rollback.

**Variação 2A:** GMUD de oferta (caso B, sessão de 10 minutos). O sistema lista apenas a oferta de biometria, o Mobile PF e o serviço de identidade, sem envolver os demais canais.
**Variação 2C:** GMUD de canal (caso C, redesenho). O sistema lista apenas o Mobile PF e as ofertas expostas nele, sem envolver Identidade como aprovador.

### 10.5 Cenário 3: modernizar o SN de login e suas ofertas

**Objetivo:** validar a migração do serviço de identidade legado para um novo provedor, sem interromper nenhum canal.

**Contexto:** o serviço de identidade Bradesco roda sobre uma base legada. A proposta é migrar a verificação de credenciais para um provedor novo, mantendo as ofertas.

| # | Passo | Responsável no teste | Resultado esperado |
|---|---|---|---|
| 1 | Cadastrar o novo provedor de identidade | Arquitetura | CI criado e relacionado ao SN |
| 2 | Manter o legado associado como "em descontinuação" | Arquitetura | Duas aplicações ligadas ao SN durante a transição |
| 3 | Mapear ofertas que dependem do SN | Arquitetura e Produto | Cinco ofertas identificadas |
| 4 | Definir migração gradual por oferta | Produto | Biometria no app primeiro; Web PJ com certificado por último |
| 5 | Registrar uma GMUD por oferta migrada | Gestor de mudança | Sequência de GMUDs independentes |
| 6 | Validar o catálogo | Governança de catálogo | Ofertas apontam para o SN com a aplicação ativa |
| 7 | Desativar o legado após estabilização | Arquitetura | Relacionamento legado inativo |
| 8 | Atualizar contratos de consumo dos canais | Arquitetura e Canais | Versão publicada e comunicada |

**Times de sustentação:**

| Nível | Time | Papel |
|---|---|---|
| SN | Sustentação Identidade | Responsável pela migração do SN |
| Aplicação nova | Sustentação Plataforma de Identidade v2 | Recebe a sustentação do novo provedor |
| Aplicação legada | Sustentação Núcleo Legado | Sustenta até a desativação |
| Ofertas | Canais Digitais PF, Canais PJ, Next, Canais Parceiros | Validam a jornada após cada migração |

**Critérios de aceitação:** o SN nunca fica sem aplicação responsável; cada oferta migra de forma independente; o catálogo reflete a aplicação ativa em todo momento; o legado só é desativado após o período combinado.

**Variação 3A:** a migração da oferta de biometria falha. A oferta volta ao legado sem alterar o SN, porque a reversão é feita no relacionamento.
**Variação 3B:** um incidente surge durante a migração. Aponta para a oferta em migração e para as duas aplicações, sem duplicar o grupo de atendimento.

### 10.6 Checklist para a mesa

- [ ] Cada SN tem nome verbo + objeto, sem canal, público ou marca
- [ ] Cada oferta tem nome verbo + objeto + qualificador
- [ ] Cada oferta aponta para um único SN
- [ ] Cada SN aponta para pelo menos uma business application
- [ ] Cada SN e cada oferta têm grupo de sustentação
- [ ] Canais não contêm regra de autenticação
- [ ] Incidentes herdam canal, oferta, SN e aplicação
- [ ] GMUDs calculam impacto pelo grafo de relacionamentos
- [ ] Modernização não quebra o relacionamento SN → oferta em nenhum momento

---

## 11. Tratamento de duplicidades no nível de SN

### 11.1 O problema

Duplicidade de SN nasce do mesmo erro: **o nome do canal entrou no nome do serviço**. Quando cada canal cria o seu "Realizar login", o negócio passa a ter cinco serviços para uma única capacidade.

| Serviço cadastrado | Canal | Problema |
|---|---|---|
| Realizar login Mobile | Bradesco Mobile PF | Nome de canal no SN |
| Login Web PF | Bradesco Web PF | Duplicidade e fora da taxonomia |
| Acesso Net Empresa | Bradesco Web PJ | Sinônimo ("acesso") |
| Autenticação Next | Next Mobile e Web | Marca no SN, duplicidade |
| Consentimento Open Finance | API Open Finance | Mesma capacidade com outro nome |

Cinco registros, uma capacidade: **autenticar o usuário**.

**Teste rápido:** se o nome do SN contém o nome de um canal, ele está errado.

### 11.2 Regra de decisão: uma capacidade, um SN

| Pergunta | Se a resposta for "sim" |
|---|---|
| A capacidade de negócio é a mesma? | Mesmo SN |
| O resultado para o negócio é o mesmo? (usuário autenticado com nível de confiança X) | Mesmo SN |
| A regra de decisão é a mesma? | Mesmo SN, com variações nas ofertas |

### 11.3 Tratamento: consolidar no SN, diferenciar nas ofertas

**SN consolidado:** `Autenticar usuário`. As cinco ofertas da seção 6.3 substituem os cinco registros.

| Fica no SN (comum) | Fica na oferta (específico) |
|---|---|
| Verificar identidade | Fator de autenticação usado |
| Emitir nível de confiança da sessão | Canal de exposição |
| Registrar tentativa e resultado | Público atendido |
| Aplicar bloqueio por tentativas | Tempo de sessão do canal |
| Consultar base de identidade | Tela e jornada |

### 11.4 Implementação diferente não justifica SN separado

O Next usa provedor de identidade próprio, e o PJ aplica alçada no login. Isso é implementação diferente, e não resultado diferente. O tratamento correto é um SN com várias business applications (Serviço de identidade Bradesco e Serviço de identidade Next) e ofertas apontando para a correta.

### 11.5 Quando manter dois SN

Mantenha SN separados apenas quando o **resultado para o negócio** é diferente:

- `Autenticar usuário` (verificar quem está acessando) e `Autorizar operação sensível` (confirmar transação com desafio adicional) são capacidades distintas, embora ambas usem biometria ou token;
- `Autenticar usuário` e `Gerenciar credenciais` (trocar senha, cadastrar biometria) são capacidades distintas, com processos e responsáveis diferentes.

**Pergunta de desempate:** quem é o dono e quem aprova a mudança? Se forem os mesmos, é o mesmo SN.

### 11.6 Como tratar os duplicados existentes

1. **Inventariar** os SN com nome de canal, sinônimo ou marca.
2. **Agrupar por capacidade**, não por nome. Compartilham business application ou resultado, são candidatos.
3. **Eleger o SN canônico**, geralmente o de maior volume de incidentes, GMUDs e relacionamentos.
4. **Migrar os relacionamentos** dos duplicados: ofertas, incidentes abertos, GMUDs em andamento, grupos e aplicações.
5. **Converter em ofertas** os duplicados que são variações de canal ou público, ou **desativá-los** quando forem sinônimos.
6. **Preservar o histórico:** incidentes e GMUDs antigos continuam apontando para o registro original, marcado como substituído. Nada é apagado.
7. **Validar com a sustentação** antes de desativar, pois regras de roteamento podem usar o nome antigo.

### 11.7 Como evitar a reincidência

- **Governança de nomes:** novo SN só com aprovação do dono do catálogo.
- **Validação automática:** regra no ServiceNow que bloqueia SN com nome contendo marca, plataforma ou público (Mobile, Web, PF, PJ, Next, Bradesco, agência, API, login).
- **Oferta antes de SN:** criar oferta primeiro, e SN só se a capacidade não existir.
- **Indicador de reuso:** um SN com uma única oferta sinaliza possível duplicidade.

### 11.8 Cenário de teste de mesa: consolidação do login

**Objetivo:** validar que a consolidação dos cinco registros em `Autenticar usuário` preserva incidentes, GMUDs, ofertas e grupos, sem perda de histórico.

| # | Passo | Responsável no teste | Resultado esperado |
|---|---|---|---|
| 1 | Listar os SN candidatos | Governança de catálogo | Cinco registros agrupados pela aplicação de identidade |
| 2 | Criar o SN canônico `Autenticar usuário` | Governança de catálogo | Registro com dono de negócio |
| 3 | Vincular as aplicações de identidade | Arquitetura | Serviço de identidade Bradesco e Next associados |
| 4 | Recriar as cinco ofertas | Produto | Ofertas com fator de autenticação e canal |
| 5 | Migrar incidentes abertos | Central de atendimento | Incidentes apontam para o canônico, com referência à origem |
| 6 | Migrar GMUDs em andamento | Gestor de mudança | Aprovações preservadas |
| 7 | Atualizar regras de roteamento | Sustentação Identidade | Grupo único no SN canônico |
| 8 | Marcar os originais como substituídos | Governança de catálogo | Status "substituído por Autenticar usuário", sem exclusão |
| 9 | Executar análise de impacto do canônico | Gestor de mudança | Lista as cinco ofertas, canais e aplicações |

**Variação 8A:** incidente aberto antes da consolidação é consultado depois. Mostra o SN canônico e preserva a oferta de origem.
**Variação 8B:** GMUD de oferta aberta após a consolidação (ex.: sessão do Mobile PF). A análise mostra só a oferta e o canal afetados.

---

## 12. Serviços técnicos que sustentam os SN

Até aqui o modelo chegou até o SN e a business application. Falta uma camada intermediária, que é o **serviço técnico**: a capacidade de plataforma que vários SN reutilizam para executar partes da sua lógica (validar biometria, emitir token, gerenciar sessão). Ela existe para que a mesma capacidade técnica não seja reimplementada dentro de cada SN.

### 12.1 Conceito e posição na cadeia

```
CANAL → OFERTA → SN → SERVIÇO TÉCNICO → BUSINESS APPLICATION / COMPONENTE → INFRAESTRUTURA
```

**Definição:** serviço técnico é uma capacidade de tecnologia, **independente de negócio e de canal**, usada por um ou mais SN.
**Pergunta que responde:** *qual capacidade de plataforma o SN precisa para funcionar?*

| Conceito | Pergunta | Exemplo |
|---|---|---|
| SN | O que o negócio entrega? | Autenticar usuário |
| Serviço técnico | Que capacidade de plataforma sustenta isso? | Validar biometria facial |
| Business application / componente | Qual software ou equipamento executa? | Motor biométrico (solução de terceiro, em produção no Bradesco) |

**Diferença-chave para o SN:** o SN responde ao negócio ("o cliente foi autenticado com nível de confiança alto?"). O serviço técnico responde à plataforma ("a verificação biométrica foi executada com sucesso, em tempo aceitável?"). Um incidente técnico pode afetar vários SN sem que o negócio tenha mudado nada.

### 12.2 Taxonomia do serviço técnico

Mantém a regra de verbo + objeto, sem canal, sem público e sem marca.

| Correto | Incorreto | Motivo |
|---|---|---|
| Validar biometria facial | Biometria app | Sem verbo, e canal no nome |
| Emitir token de uso único | Token SMS | Meio no nome, não capacidade |
| Gerenciar sessão autenticada | Sessão Mobile | Canal no nome |
| Validar certificado digital | Certificado PJ | Público no nome |
| Consultar base de identidade | Base cliente | Sem verbo, nome de dado |

### 12.3 Realizar login: como o termo aparece em cada nível

"Realizar login" é um termo muito usado pelos times e precisa de um lugar certo no modelo. Ele **não deve ser o nome do SN**, porque o SN é a capacidade de negócio, e não a ação do usuário em um canal. Mas ele é um excelente **nome de oferta**, porque descreve a jornada que o cliente executa em um canal específico, com qualificador.

| Nível | Nome | Observação |
|---|---|---|
| SN | Autenticar usuário | Capacidade de negócio, reutilizada por todos os canais |
| Oferta | Realizar login de cliente PF por biometria no app | Jornada do cliente no Mobile PF |
| Oferta | Realizar login de cliente PF por senha e token na web | Jornada no Web PF |
| Oferta | Realizar login de usuário PJ com certificado digital | Jornada no Net Empresa |
| Oferta | Realizar login de cliente Next por senha e biometria | Jornada no Next Mobile e Web |
| Oferta | Realizar login de parceiro com consentimento OAuth | Jornada na API Open Finance |

**Regra prática:** se o nome de um SN começa com "Realizar", é provável que ele seja uma oferta. Se o nome contém o canal ou a marca, ele é um SN mal nomeado (ver seção 11).

### 12.4 Serviços técnicos que sustentam o SN Autenticar usuário

| Serviço técnico | O que faz | Usado por SN | Business application / componente | Time de sustentação |
|---|---|---|---|---|
| Validar senha | Verifica credencial de conhecimento | Autenticar usuário, Gerenciar credenciais | Serviço de identidade | Sustentação Identidade |
| Validar biometria facial | Compara a face capturada com o template cadastrado | Autenticar usuário, Autorizar operação sensível | Motor biométrico | Sustentação Biometria |
| Validar biometria digital | Compara impressão digital com o template | Autenticar usuário, Autorizar operação sensível | Motor biométrico | Sustentação Biometria |
| Emitir token de uso único | Gera e valida código OTP ou push | Autenticar usuário, Autorizar operação sensível, Gerenciar credenciais | Plataforma de token e notificação | Sustentação Canais Seguros |
| Validar certificado digital | Valida cadeia e revogação de certificado ICP-Brasil | Autenticar usuário (PJ) | Serviço de certificados | Sustentação Identidade |
| Gerenciar sessão autenticada | Cria, renova e encerra sessão com nível de confiança | Autenticar usuário, Consultar saldo, Transferir valores | Gateway de sessão | Sustentação Plataforma de Canais |
| Avaliar risco do dispositivo | Analisa dispositivo, localização e comportamento | Autenticar usuário, Transferir valores | Motor antifraude | Sustentação Risco e Fraude |
| Consultar base de identidade | Busca dados cadastrais e vínculos de representação | Autenticar usuário, Autorizar operação sensível | Diretório corporativo | Sustentação Identidade |

**Leitura:** a coluna "Usado por SN" é o ponto central. `Validar biometria facial` aparece em dois SN, e `Emitir token de uso único` em três. Isso mostra o reuso que justifica a camada técnica.

### 12.5 Diagrama: SN e serviços técnicos

```mermaid
flowchart LR
    subgraph SN[Serviços de Negócio]
        S1[Autenticar usuário]
        S2[Autorizar operação sensível]
        S3[Gerenciar credenciais]
        S4[Transferir valores]
        S5[Consultar saldo]
    end

    subgraph ST[Serviços técnicos]
        T1[Validar senha]
        T2[Validar biometria facial]
        T3[Emitir token de uso único]
        T4[Validar certificado digital]
        T5[Gerenciar sessão autenticada]
        T6[Avaliar risco do dispositivo]
        T7[Consultar base de identidade]
    end

    S1 --> T1
    S1 --> T2
    S1 --> T4
    S1 --> T5
    S1 --> T6
    S1 --> T7
    S2 --> T2
    S2 --> T3
    S2 --> T7
    S3 --> T1
    S3 --> T3
    S4 --> T5
    S4 --> T6
    S5 --> T5
```

**Como ler:** `Gerenciar sessão autenticada` é usada por três SN (Autenticar, Transferir e Consultar saldo). Se o gateway de sessão mudar, a análise de impacto precisa mostrar esses três SN e todas as suas ofertas.

### 12.6 Exemplo de cadeia completa: Realizar login por biometria no app

| Camada | Elemento | Observação |
|---|---|---|
| Canal | Bradesco Mobile PF | Autoatendimento |
| Oferta | Realizar login de cliente PF por biometria no app | Jornada do cliente |
| SN | Autenticar usuário | Capacidade de negócio |
| Serviços técnicos | Validar biometria facial, Gerenciar sessão autenticada, Avaliar risco do dispositivo, Consultar base de identidade | Capacidades de plataforma |
| Business applications / componentes | Motor biométrico, Gateway de sessão, Motor antifraude, Diretório corporativo | Execução |
| Sustentação do SN | Sustentação Identidade | Regra de autenticação |
| Sustentação da oferta | Sustentação Canais Digitais PF | Jornada no app |
| Sustentação dos serviços técnicos | Biometria, Plataforma de Canais, Risco e Fraude | Cada serviço técnico tem seu time |

### 12.7 Análise de impacto por serviço técnico

**Caso: troca do fornecedor do motor biométrico.**

| Nível | Impactado | Tipo de impacto |
|---|---|---|
| Serviço técnico | Validar biometria facial, Validar biometria digital | Alteração direta |
| SN | Autenticar usuário, Autorizar operação sensível | Herdam a mudança sem alterar a regra de negócio |
| Ofertas | Realizar login por biometria no app, Autorizar transferência por biometria | Dependem do serviço técnico |
| Canais | Mobile PF, Next Mobile | Jornada inalterada para o cliente, mas exige teste |
| Times | Sustentação Biometria (técnico), Sustentação Identidade e Canais Digitais PF (SN e oferta) | Aprovam e validam |
| Operação | GMUD obrigatória, com teste de taxa de falso negativo | Plano de rollback com motor antigo ativo |

**Risco:** alto, porque afeta a autenticação de clientes em todo o app.
**Observação:** o SN não muda. Se a análise de impacto partisse do SN, esse risco ficaria invisível. É por isso que a camada técnica existe.

### 12.8 Mapeamento no ServiceNow (CSDM)

O modelo de dados de serviços do ServiceNow (CSDM) já prevê uma camada técnica. A correspondência sugerida é:

| Conceito deste documento | Referência CSDM (validar na instância) |
|---|---|
| Canal | Business Application ou CI de canal |
| Oferta | Service Offering |
| SN | Business Service |
| Serviço técnico | Technical Service |
| Business application / componente | Application Service, Application ou CI técnico |
| Time de sustentação | Grupo de atribuição (*Assignment Group*) |

**Relacionamentos:** Service Offering → Business Service (*uses*), Business Service → Technical Service (*depends on*), Technical Service → Application ou CI (*runs on*).

### 12.9 Regras para o serviço técnico

- **Não tem canal, público ou marca** no nome;
- **Pode ser usado por vários SN**; se for usado por um só, provavelmente é parte do SN, e não serviço técnico separado;
- **Tem time de sustentação próprio**, que responde por disponibilidade e desempenho da capacidade;
- **Tem indicadores técnicos** (latência, taxa de erro, disponibilidade), diferentes dos indicadores de negócio do SN;
- **Não contém regra de negócio.** Se o motor biométrico decidir se um cliente pode transferir, a regra está no lugar errado: ela pertence ao SN `Autorizar operação sensível`.

### 12.10 Cenário de teste de mesa: incidente em serviço técnico compartilhado

**Objetivo:** validar que um incidente em `Gerenciar sessão autenticada` é atribuído ao time técnico e propagado corretamente para os SN afetados.

**Contexto:** clientes relatam que a sessão do app encerra sozinha após poucos segundos.

| # | Passo | Responsável no teste | Resultado esperado |
|---|---|---|---|
| 1 | Registrar o incidente pelo canal Mobile PF | Central de atendimento | Incidente com canal informado |
| 2 | Identificar o serviço técnico pela oferta afetada | Analista de triagem | Serviço técnico: Gerenciar sessão autenticada |
| 3 | Sistema lista os SN dependentes | Sistema | Autenticar usuário, Transferir valores, Consultar saldo |
| 4 | Atribuir ao grupo técnico | Sistema | Grupo primário: Sustentação Plataforma de Canais |
| 5 | Notificar os grupos de SN | Sistema | Cópia para Identidade, Pagamentos, Conta Corrente |
| 6 | Verificar se há GMUD recente no componente | Analista | Sistema lista a GMUD de gateway de sessão da semana anterior |

**Critérios de aceitação:** incidente tem serviço técnico, SN dependentes e grupo primário; a notificação chega aos grupos dos SN afetados; a GMUD recente aparece como possível causa.

---

## 13. Próximos passos

Inclui agora a validação do serviço técnico:

1. **Validar a taxonomia** com arquitetura e produto, principalmente os qualificadores de oferta de login e a lista de serviços técnicos.
2. **Levantar o inventário real** de SN, serviços técnicos, ofertas e aplicações de identidade.
3. **Confirmar com ServiceNow** se a instância usa CSDM e quais tabelas e relacionamentos estão disponíveis.
4. **Executar a mesa** dos cenários, incluindo o de incidente em serviço técnico compartilhado.
5. **Definir o dono do catálogo** e o processo de aprovação de novos SN, serviços técnicos e ofertas.
6. **Medir o reuso** em duas direções: quantos SN usam cada serviço técnico, e quantas ofertas usam cada SN.

1. **Validar a taxonomia** com arquitetura e produto, principalmente os qualificadores de oferta de login.
2. **Levantar o inventário real** de SN, ofertas e business applications de identidade, no lugar dos exemplos.
3. **Confirmar com ServiceNow** os nomes de tabelas e relacionamentos disponíveis na instância.
4. **Executar a mesa** dos cenários de incidente, GMUD, modernização e consolidação, com representantes de sustentação.
5. **Definir o dono do catálogo** e o processo de aprovação de novos SN e ofertas.
6. **Medir o reuso:** quantas ofertas reusam cada SN, e quantos canais reusam cada oferta.

---

## 14. Glossário rápido

| Termo | Significado neste documento |
|---|---|
| Canal | Porta de acesso (app, web, agência, API) |
| Oferta de serviço | SN exposto a um público por canal, com qualificador |
| Serviço de negócio (SN) | Capacidade reutilizável, verbo + objeto |
| Business application | Software que executa a regra e guarda os dados |
| Time de sustentação | Grupo responsável pela operação de um SN, oferta ou aplicação |
| GMUD | Gestão de mudanças (*change*) no ServiceNow |
| Análise de impacto | Mapeamento do que muda quando um elemento muda |
| Teste de mesa | Simulação do processo com papéis definidos, sem executar em produção |
| Fator de autenticação | Elemento usado para confirmar a identidade (biometria, senha, token, certificado) |
| Serviço técnico | Capacidade de plataforma, sem canal nem regra de negócio, reutilizada por vários SN |
| Realizar login (oferta) | Nome da jornada do cliente em um canal específico, com qualificador |
