# RM ConsultaSQL Viewer (TOTVS RM)

Uma página web **moderna (tema escuro estilo GitHub)** para executar consultas do endpoint **ConsultaSQLServer** do TOTVS RM e visualizar o resultado em **Tabela** ou **JSON**, com exportação para **CSV/JSON**.

> ⚠️ **Segurança**
> - Este projeto faz autenticação via **Bearer/JWT** usando **usuário e senha do RM**.
> - Não comite credenciais no GitHub.
> - Para publicar “para uso geral”, proteja o RM (VPN / allowlist de IP / reverse proxy / WAF).
> - O usuário final verá a URL montada e fornecerá credenciais para gerar o token.

---

## ✨ Features
- UI estilo **GitHub Dark**
- Monta e valida a URL da consulta (campos inválidos ficam em vermelho)
- Abas: **Tabela** e **JSON**
- Paginação: mostra **100 primeiras linhas** + botão **Exibir mais**
- Exportação: **CSV** e **JSON**
- Clique em qualquer célula para **copiar** o valor
- Limites server-side:
  - **1000 linhas** (máximo)
  - **10 colunas** (máximo)
- Formatação numérica PT-BR no backend (`.` milhar e `,` decimal com 2 casas)

---

## 📸 Screenshot
Coloque um print da aplicação aqui:
- `assets/screenshot.png`

---

## 🧩 Como funciona
1. O front monta a URL da consulta:
