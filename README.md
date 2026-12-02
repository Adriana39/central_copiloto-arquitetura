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

#Demostração
<img width="2880" height="1800" alt="05-dashboard" src="https://github.com/user-attachments/assets/dbc42787-6076-48b3-bf2d-8f1768877420" />
<img width="2880" height="1800" alt="04-prospeccao" src="https://github.com/user-attachments/assets/fc4424a9-1273-4ea9-818f-88653b619c9a" />
<img width="2880" height="1800" alt="03-vendas" src="https://github.com/user-attachments/assets/443c727e-5779-476c-ab8b-0e155109d1a2" />
<img width="2880" height="1800" alt="02-atendimento" src="https://github.com/user-attachments/assets/a2556e6a-a0c1-44c2-978b-ccd83afedd92" />
<img width="2880" height="1800" alt="01-inicio" src="https://github.com/user-attachments/assets/b606cedf-59da-4c53-8e4b-7706f397e2fc" />
<img width="2880" height="1800" alt="07-atendimento-claro" src="https://github.com/user-attachments/assets/0234f5cb-d2b8-4a42-be71-445acde91cfe" />
<img width="2880" height="1800" alt="06-dashboard-claro" src="https://github.com/user-attachments/assets/0220f1fa-e4be-4852-be72-5924f478737e" />

