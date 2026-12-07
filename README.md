# INTEVORA — Central Copiloto

> Plataforma multi-tenant de atendimento inteligente, triagem comercial e acompanhamento de leads via WhatsApp, construída para pequenas e médias empresas com foco em agilidade operacional e visibilidade de funil.

**Estágio:** em fase de testes com clientes reais. O código-fonte fica em repositório privado; este repositório apresenta a arquitetura e as telas.

---

## 🎯 Visão Geral do Projeto

Muitas operações comerciais e de serviços perdem oportunidades todos os dias por demora no primeiro contato, informações desencontradas no WhatsApp e falta de padrão na triagem inicial.

A **Central Copiloto** atua como uma camada inteligente entre o canal de atendimento (WhatsApp) e a equipe comercial.

### ✅ O que já funciona
- **Recepção e triagem automatizada:** identifica a intenção do cliente, coleta os dados do pedido ou do agendamento e responde dúvidas frequentes.
- **Handoff estruturado para humanos:** entrega à equipe o resumo da conversa, a temperatura do lead e a próxima ação sugerida.
- **Copiloto de vendas:** detecta objeções do cliente (preço, decisão em conjunto, comparação com concorrente) e sugere respostas para o vendedor revisar.
- **Agenda e reuniões:** a IA oferece horários, agenda a reunião e gera a sala de videoconferência.
- **Follow-up e pós-venda:** lembretes de retorno e pedido de avaliação ao final do atendimento.
- **Prospecção ativa B2B:** diagnóstico da empresa a partir de dados públicos e roteiro de abordagem para revisar e enviar.
- **Dashboard:** funil de vendas, taxa de conversão e indicadores do atendimento da IA.
- **Áudio recebido:** o cliente manda áudio e o sistema o transcreve para a IA e para a equipe.
- **Resposta por áudio no painel:** o vendedor grava, ouve e envia mensagem de voz sem sair do painel; chega no WhatsApp como mensagem de voz.
- **Acompanhamento em cascata:** retomada de quem parou de responder, lembretes depois do orçamento, fila "Aguardando" por temperatura e reativação de leads parados (veja a seção abaixo).
- **Envio de arquivos:** a equipe anexa PDF de orçamento, fotos e planilhas na conversa.
- **Multi-tenant:** cada cliente tem painel e banco próprios, de forma independente.
- **Tema claro e escuro.**

### 🛠️ Em desenvolvimento
- **Painel como PWA:** instalável e com melhor uso no celular.

---

## 🏗️ Arquitetura da Solução

Arquitetura modular e containerizada, com Docker Compose, o que facilita o deploy e o isolamento entre clientes.

```text
[ Cliente / WhatsApp ]
         │
         ▼
[ Evolution API ] ◄──► [ Postgres + Redis da própria Evolution ]
         │ webhook
         ▼
[ Back-end Node.js (Express + Socket.io) ]
         ├──► [ IA: Gemini / Groq / Anthropic (texto + transcrição de áudio) ]
         ├──► [ SQLite por cliente (conversas, leads, agenda) ]
         └──► [ PostgreSQL (cadastro de clientes e nichos) ]
         │ tempo real (Socket.io)
         ▼
[ Painel Web React + Vite ]
```

### Decisões técnicas
- **Isolamento por cliente:** cada cliente tem seu painel, back-end e banco, então o problema de um não afeta os outros.
- **Sem mensagem "fantasma":** se o envio pelo WhatsApp falha, a mensagem não é gravada no histórico e o painel mostra o erro.
- **Provedor de IA configurável:** Gemini, Groq ou Anthropic, escolhido por variável de ambiente.
- **Segredos fora do código:** chaves e senhas ficam em variáveis de ambiente, com `.env.example` documentando o que é necessário.
- **Testes automáticos** no back-end (Node test runner).
- **HTTPS automático** com Caddy na publicação.

### Tecnologias
Node.js · Express 5 · Socket.io · SQLite · PostgreSQL · React · Vite · Tailwind CSS · Docker Compose · Caddy · Evolution API

---

## 🔄 Pipeline do funil

Cada conversa do WhatsApp vira um lead e anda por estas etapas. A IA conduz o primeiro atendimento; a partir do lead qualificado, quem responde é o vendedor, com o Copiloto sugerindo as respostas.

```mermaid
flowchart TD
    W([Mensagem no WhatsApp]) --> T["<b>Triagem</b><br/>IA responde, tira dúvidas<br/>e coleta os dados"]
    T -->|lead qualificado| V["<b>Vendas</b><br/>vendedor atende<br/>com o Copiloto"]
    T -->|sem perfil ou<br/>fora do momento| N["<b>Nutrindo</b><br/>volta numa data<br/>30 · 60 · 90 dias"]
    V --> AG["<b>Reunião / medição</b><br/>agendada"]
    V --> O["<b>Orçamento enviado</b>"]
    AG --> O
    O --> G([Ganho])
    O --> P([Perdido<br/>com o motivo])
    O -->|não respondeu<br/>aos lembretes| E["<b>Esfriou</b>"]
    E --> D{vendedor<br/>decide}
    D -->|encerrar| P
    D -->|voltar numa data| N
    N -->|a data chegou:<br/>Retomar hoje| V
    N -->|cliente voltou<br/>a escrever| T
```

## 🌊 Cascata de acompanhamento: nenhum lead esquecido

O acompanhamento funciona em níveis. O que um nível não resolve, o seguinte pega, até chegar a uma pessoa da equipe.

```mermaid
flowchart TD
    N1["<b>1. Triagem pela IA</b><br/>resposta imediata, dados do pedido e nota de qualificação"]
    N2["<b>2. Copiloto de objeções</b><br/>detecta a objeção (preço, decisão em conjunto, concorrente)<br/>e sugere respostas para o vendedor revisar"]
    N3["<b>3. Retomada e follow-up</b><br/>sumiu antes do orçamento: 4h · 24h · 3 dias<br/>depois do orçamento: 24h · 48h · 72h"]
    N4["<b>4. Reativação</b><br/>Esfriou · Paradas (7+ dias sem mensagem)<br/>Nutrindo com data de volta"]
    N5["<b>5. Fila Aguardando</b><br/>quem espera resposta de uma pessoa,<br/>por temperatura (quente · morno · frio) e tempo de espera"]
    N1 -->|lead quer comprar| N2
    N1 -->|parou de responder| N3
    N2 -->|orçamento enviado| N3
    N3 -->|lembretes sem resposta| N4
    N3 -->|cliente respondeu ou<br/>pediu atendente| N5
    N4 -->|um clique do vendedor| N5
```

**Regras que valem em todos os níveis**
- **Horário comercial:** o envio automático só acontece no horário de cada cliente; o que vence à noite sai uma vez só, na abertura.
- **Humano no controle:** quando alguém assume a conversa, os lembretes param; em Vendas a IA só escreve rascunhos e o vendedor aprova.
- **O cliente manda:** se ele responde, a régua para; se pede para não receber mais mensagens, nunca mais entra em régua.
- **Nada some:** a mensagem só é gravada depois que o WhatsApp confirma o envio.

---

## 📸 Demonstração

> As telas usam **dados de demonstração** (nomes, telefones e números fictícios).

### Tela Inicial
<img width="2880" height="1800" alt="01-login" src="imagens/01-login.png" />

### Atendimento & Triagem
<img width="2880" height="1800" alt="02-atendimento" src="imagens/02-atendimento.png" />

### Vendas
<img width="2880" height="1800" alt="03-vendas" src="imagens/03-vendas.png" />

### Prospecção
<img width="2880" height="1800" alt="04-prospeccao" src="imagens/04-prospeccao.png" />

### Dashboard
<img width="2880" height="1800" alt="05-dashboard" src="imagens/05-dashboard.png" />

### Painel no tema claro
<img width="2880" height="1800" alt="07-atendimento-claro" src="imagens/07-atendimento-claro.png" />
<img width="2880" height="1800" alt="06-vendas-claro" src="imagens/06-vendas-claro.png" />

---

## 👩‍💻 Autoria

Projeto idealizado e desenvolvido por **Adriana**, da **Intevora**.

- GitHub: https://github.com/Adriana39
- LinkedIn: https://www.linkedin.com/in/adriana-fs/


