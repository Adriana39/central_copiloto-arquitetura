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


<img width="2880" height="1800" alt="01-inicio" src="https://github.com/user-attachments/assets/2e55367f-22f8-47f6-aaac-d1de2c025a9b" />
<img width="2880" height="1800" alt="07-atendimento-claro" src="https://github.com/user-attachments/assets/b4ebcbe0-c959-494c-b399-683597b17cb5" />
<img width="2880" height="1800" alt="06-dashboard-claro" src="https://github.com/user-attachments/assets/645e5daa-a195-4036-9e37-6805475bdda6" />
<img width="2880" height="1800" alt="05-dashboard" src="https://github.com/user-attachments/assets/f1fdb792-2d48-4569-9ccd-086dfe2f51a9" />
<img width="2880" height="1800" alt="04-prospeccao" src="https://github.com/user-attachments/assets/ee5b2482-4fab-46e5-9ec3-60a38afc0a42" />
<img width="2880" height="1800" alt="03-vendas" src="https://github.com/user-attachments/assets/d8881635-8461-4b5d-a452-16b6225f4abc" />
<img width="2880" height="1800" alt="02-atendimento" src="https://github.com/user-attachments/assets/f78a4289-60c8-4b09-b04a-88c3b2953932" />
