# INTEVORA — Central Copiloto de IA

> Plataforma multi-tenant de atendimento inteligente, triagem comercial e acompanhamento de leads via WhatsApp, construída para pequenas e médias empresas com foco em agilidade operacional e visibilidade de funil.

---


## 🎯 Visão Geral do Projeto

Muitas operações comerciais e de serviços perdem oportunidades diariamente por demora no primeiro contato, informações desencontradas no WhatsApp e falta de padronização na triagem inicial.

A **Central Copiloto de IA** resolve esse gargalo atuando como uma camada inteligente entre o canal de atendimento (WhatsApp) e a equipe comercial:
- **Recepção e triagem automatizada:** identifica a intenção do cliente, coleta dados essenciais do pedido ou agendamento e responde dúvidas frequentes.
- **Processamento multimodal:** suporte a mensagens de texto e áudio (transcrição e resposta contextualizada).
- **Handoff estruturado para humanos:** entrega o resumo organizado da conversa para o consultor ou gestor assumir o fechamento com contexto completo.
- **Isolamento multi-tenant:** arquitetura preparada para operar múltiplas instâncias e ambientes (produção e demonstração) de forma independente.

---

## 🏗️ Arquitetura da Solução

O sistema foi projetado em arquitetura modular e containerizada, garantindo facilidade de deploy, isolamento de serviços e escalabilidade horizontal.

```text
[ Cliente / WhatsApp ]
         │
         ▼
[ Evolution API (Webhook / Mensageria) ]
         │
         ▼
[ Back-end / Orquestrador de Fluxos ] ◄───► [ Redis (Cache / Filas / Estado) ]
         │
         ├──► [ Serviços de IA (LLM + Transcrição de Áudio) ]
         ├──► [ PostgreSQL (Persistência Multi-tenant & Histórico) ]
         │
         ▼
[ Painel Web / PWA (Gestão, Métricas & Acompanhamento) ]



```

## 📸 Demonstração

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

### Opção Painel Claro
<img width="2880" height="1800" alt="07-atendimento-claro" src="https://github.com/user-attachments/assets/30f5c376-ee05-43f9-8cb9-acd04ea44957" />
<img width="2880" height="1800" alt="06-dashboard-claro" src="https://github.com/user-attachments/assets/c80d7554-57eb-40e7-9eb8-a5c71ff85477" />


