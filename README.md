# INTEVORA — Central Copiloto de IA

> Plataforma multi-tenant de atendimento inteligente, triagem comercial e acompanhamento de leads via WhatsApp, construída para pequenas e médias empresas com foco em agilidade operacional e visibilidade de funil.

**Estágio:** em fase de testes com clientes reais. O código-fonte fica em repositório privado; este repositório apresenta a arquitetura e as telas.

---

## 🎯 Visão Geral do Projeto

Muitas operações comerciais e de serviços perdem oportunidades todos os dias por demora no primeiro contato, informações desencontradas no WhatsApp e falta de padrão na triagem inicial.

A **Central Copiloto de IA** atua como uma camada inteligente entre o canal de atendimento (WhatsApp) e a equipe comercial.

### ✅ O que já funciona
- **Recepção e triagem automatizada:** identifica a intenção do cliente, coleta os dados do pedido ou do agendamento e responde dúvidas frequentes.
- **Handoff estruturado para humanos:** entrega à equipe o resumo da conversa, a temperatura do lead e a próxima ação sugerida.
- **Copiloto de vendas:** detecta objeções do cliente (preço, decisão em conjunto, comparação com concorrente) e sugere respostas para o vendedor revisar.
- **Agenda e reuniões:** a IA oferece horários, agenda a reunião e gera a sala de videoconferência.
- **Follow-up e pós-venda:** lembretes de retorno e pedido de avaliação ao final do atendimento.
- **Prospecção ativa B2B:** diagnóstico da empresa a partir de dados públicos e roteiro de abordagem para revisar e enviar.
- **Dashboard:** funil de vendas, taxa de conversão e indicadores do atendimento da IA.
- **Áudio recebido:** o cliente manda áudio e o sistema o transcreve para a IA e para a equipe.
- **Envio de arquivos:** a equipe anexa PDF de orçamento, fotos e planilhas na conversa.
- **Multi-tenant:** cada cliente tem painel e banco próprios, de forma independente.
- **Tema claro e escuro.**

### 🛠️ Em desenvolvimento
- **Resposta por áudio no painel:** o vendedor grava e envia mensagem de voz sem sair do painel. A entrega pelo WhatsApp já foi validada em teste; falta a interface de gravação.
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

## 📸 Demonstração

> As telas usam **dados de demonstração** (nomes, telefones e números fictícios).

### Tela Inicial
<img width="2880" height="1800" alt="01-inicio" src="https://github.com/user-attachments/assets/dfdd75bb-dc98-4379-bda1-7a86e1fd6298" />

### Atendimento & Triagem
<img width="2880" height="1800" alt="02-atendimento" src="https://github.com/user-attachments/assets/f4051b90-7aee-4fdb-9bc3-4378f9463bfb" />

### Vendas
<img width="2880" height="1800" alt="03-vendas" src="https://github.com/user-attachments/assets/5f0d5ff0-84e5-4092-85b9-7136d72a9338" />

### Prospecção
<img width="2880" height="1800" alt="04-prospeccao" src="https://github.com/user-attachments/assets/d275f171-35cf-49be-a6af-6024e4287083" />

### Dashboard
<img width="2880" height="1800" alt="05-dashboard" src="https://github.com/user-attachments/assets/cd887e33-a37f-449a-ae40-312487b843c3" />

### Painel no tema claro
<img width="2880" height="1800" alt="07-atendimento-claro" src="https://github.com/user-attachments/assets/30f5c376-ee05-43f9-8cb9-acd04ea44957" />
<img width="2880" height="1800" alt="06-dashboard-claro" src="https://github.com/user-attachments/assets/c80d7554-57eb-40e7-9eb8-a5c71ff85477" />

---

## 👩‍💻 Autoria

Projeto idealizado e desenvolvido por **Adriana**, da **Intevora**.

- GitHub: https://github.com/Adriana39
- LinkedIn: https://www.linkedin.com/in/adriana-fs/


