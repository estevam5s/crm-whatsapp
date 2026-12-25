<div align="center">

<img src="docs/marca/logo.svg" alt="Logo: ZapFunnel (protótipo)" width="120" />

# ZapFunnel (protótipo): as telas do CRM de WhatsApp

**O desenho das telas que deu origem ao ZapFunnel: funil, conversas, contatos, relatórios e painel admin.**

Este repositório é o protótipo navegável feito com o v0. **Os dados são de exemplo**: não há banco, login real nem ligação com o WhatsApp. O sistema de verdade, com motor de mensagens, conversas e automações, está no ar em outro repositório.

🔗 **Sistema em produção:** [whats.sysresearch.com.br](https://whats.sysresearch.com.br) · **Código do sistema:** [github.com/micro-saas-de-sucesso/zapfunnel-crm-saas](https://github.com/micro-saas-de-sucesso/zapfunnel-crm-saas)

> 🤝 **Vai continuar o projeto (você ou outro agente/dev)?** Melhorias do produto vão para o repositório de produção. Aqui, cada número da tela sai de arquivos em `lib/` com dados inventados.

<br/>

![Next.js 16](https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React 19](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge&logo=shadcnui&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-FF6384?style=for-the-badge&logoColor=white)
![v0](https://img.shields.io/badge/v0-000000?style=for-the-badge&logo=v0&logoColor=white)

</div>

---

## 📑 Sumário

1. [O que é](#-o-que-é)
2. [É um SaaS ou Micro-SaaS?](#-é-um-saas-ou-micro-saas)
3. [Visão geral em números](#-visão-geral-em-números)
4. [Telas](#-telas)
5. [Arquitetura](#-arquitetura)
6. [Como rodar localmente](#-como-rodar-localmente)
7. [Estrutura de pastas](#-estrutura-de-pastas)
8. [Perguntas frequentes](#-perguntas-frequentes)
9. [Licença](#-licença)

---

## 🎯 O que é

ZapFunnel, CRM de vendas para WhatsApp: protótipo navegável das telas de funil, contatos, conversas, conexão por QR Code, relatórios com mapa, plano e painel admin, com dados de exemplo. Next.js, TypeScript e shadcn/ui.

---

## 🏷 É um SaaS ou Micro-SaaS?

O ZapFunnel é um SaaS. Este repositório é só o protótipo das telas dele.

---

## 📊 Visão geral em números

| Item | Quantidade |
|---|---|
| Arquivos no repositório | 84 |
| Linhas de código | 7.548 |
| Linguagens principais | TypeScript (telas), TypeScript, CSS, JavaScript (módulos) |
| Telas (rotas de página) | 12 |

Contagem de 25/12/2026, sem dependências nem arquivos gerados pela instalação.

---

## 🧩 Telas

| Rota | O que mostra |
|---|---|
| `/` | página de apresentação com recursos e preços |
| `/login` | tela de entrada, sem validação real |
| `/dashboard` | indicadores, funil resumido e contatos recentes |
| `/funil` | quadro de etapas com cartões |
| `/inbox` | conversas |
| `/contatos` | tabela de contatos |
| `/conectar` | conexão por QR Code (simulada) |
| `/relatorios` | gráficos e mapa |
| `/gerenciar-plano`, `/perfil`, `/configuracoes` | conta |
| `/admin` | visão da plataforma: receita, clientes e produtos |

---

## 🧠 Arquitetura

```text
Navegador
   ▼
Next.js 16 (App Router)
   ├── app/          12 telas
   ├── components/   landing, crm, admin e ui
   └── lib/          dados de exemplo e formatação
```

Não há rota de API nem variável de ambiente.

---

## 💻 Como rodar localmente

```bash
npm install
npm run dev      # http://localhost:3000
npm run build
```

---

## 📁 Estrutura de pastas

```text
app/                 as telas
components/crm/      quadro, conversas, indicadores e gráficos
components/admin/    painel da plataforma
components/landing/  página de apresentação
components/ui/       peças do shadcn/ui
lib/                 dados de exemplo
```

---

## ❓ Perguntas frequentes

**Ele envia mensagens pelo WhatsApp?**
Este protótipo não. O sistema em produção, sim.

**Os números do painel são reais?**
Não. São dados de exemplo para mostrar o desenho.

---

## 📄 Licença

Software proprietário. Todos os direitos reservados. Uso restrito ao titular do repositório e a quem ele autorizar.

---

<div align="center">

Feito por [Estevam Souza](https://www.estevamsouza.com.br)

</div>
