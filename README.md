# INTEVORA — Central Copiloto de IA

> Plataforma multi-tenant de atendimento inteligente, triagem comercial e acompanhamento de leads via WhatsApp, construída para pequenas e médias empresas com foco em agilidade operacional e visibilidade de funil.

---
<img width="2880" height="1800" alt="01-inicio" src="https://github.com/user-attachments/assets/bbb655a8-973b-4425-ab33-95e63c28c5a6" />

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
