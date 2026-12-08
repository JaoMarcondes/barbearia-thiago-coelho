# 💈 Coelho Barber: site com agendamento online e campanhas por WhatsApp

Site completo para a barbearia **Coelho Barber**, com páginas de serviços, produtos, contato e **agendamento online**. Os clientes criam conta e marcam horário pelo site. O barbeiro tem um painel para **enviar campanhas pelo WhatsApp** aos clientes que autorizaram receber promoções.

## ✨ Funcionalidades

- **Páginas do site:** início, serviços, produtos, agendamento e contato
- **Cadastro e login de clientes** com Supabase Auth
- **Agendamento online** vinculado ao cliente autenticado
- **Painel do barbeiro** (acesso restrito à equipe) para criar campanhas
- **Envio de mensagens pelo WhatsApp** com a API oficial da Meta (WhatsApp Cloud API), usando templates aprovados
- **Consentimento (opt-in):** só recebe campanha quem aceitou promoções no cadastro

## 🏗️ Arquitetura

```
Cliente cria conta → Supabase (tabela customers)
Barbeiro cria campanha → Backend Python/Flask → Meta WhatsApp Cloud API → Cliente
```

## 🛠️ Tecnologias

- **Front-end:** HTML, CSS e JavaScript
- **Back-end:** Python com Flask
- **Banco de dados e autenticação:** Supabase (PostgreSQL)
- **Integração:** Meta WhatsApp Cloud API

## 🔒 Segurança

- O backend valida a sessão do Supabase e exige conta da equipe para enviar campanhas
- O token da Meta fica apenas no backend (arquivo `.env`), nunca no front-end ou no repositório
- Limite configurável de destinatários por envio

## ⚙️ Como executar

Veja o passo a passo completo em [PYTHON-WHATSAPP.md](PYTHON-WHATSAPP.md). Em resumo:

1. Execute os scripts da pasta `supabase/` no SQL Editor do Supabase
2. Copie `backend/.env.example` para `backend/.env` e preencha as variáveis
3. Instale as dependências: `pip install -r backend/requirements.txt`
4. Rode o backend: `python backend/app.py`
5. Abra o front-end com o Live Server

## 📁 Estrutura

```
├── index.html, servicos.html, produtos.html, agendar.html, contato.html
├── css/        → estilos
├── js/         → lógica do site e integração com o Supabase
├── backend/    → API em Python/Flask para o WhatsApp
└── supabase/   → scripts SQL do banco
```

---

Desenvolvido por [João Guilherme Marcondes](https://www.linkedin.com/in/joaoguilhermemarcondes)
