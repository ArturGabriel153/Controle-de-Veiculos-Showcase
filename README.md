> Sistema descontinuado em agosto de 2026. O [Trajeto](https://github.com/ArturGabriel153/Trajeto-Showcase) assumiu a frota, com o histórico preservado. Esta vitrine fica como registro da primeira geração.

<div align="center">

# 🚗 Controle de Veículos — Showcase

**Sistema interno de gestão de frota corporativa**  
Colaboradores solicitam veículos, o gestor aprova e confirma entrega/devolução com controle de KM — com troca de responsável auditada, quiosque com foto e relatórios agregados.

<br/>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GSAP](https://img.shields.io/badge/GSAP_3-88CE02?style=for-the-badge&logo=greensock&logoColor=white)

![Zero Build](https://img.shields.io/badge/zero_build-required-4ade80?style=flat-square)
![CDN only](https://img.shields.io/badge/CDN_only-no_npm-60a5fa?style=flat-square)
![Dark Mode](https://img.shields.io/badge/dark_mode-supported-a78bfa?style=flat-square)
![Responsive](https://img.shields.io/badge/responsive-yes-34d399?style=flat-square)

</div>

---

## 💼 Visão de Negócio

> **Problema** — O controle de chaves e veículos da empresa era informal: sem registro de quem retirou cada veículo, quando devolveu, quantos quilômetros rodou ou para quem a chave foi repassada no meio do caminho.
>
> **Solução** — Sistema interno que digitaliza o ciclo completo: colaborador solicita → admin aprova → entrega com KM inicial → uso (com troca de responsável auditada) → devolução com KM final. Um quiosque com tablet fotografa o motorista na retirada e na devolução.
>
> **Resultado** — Rastreabilidade total da frota: quem está com cada veículo agora, cadeia de custódia de cada chave, quilometragem por veículo, atrasos marcados automaticamente e relatórios agregados para a gestão.

| | |
|---|---|
| **Contexto** | Comercial Maranguape — frota corporativa |
| **Usuários** | Colaboradores + gestor de frota (admin) + TI |
| **Substitui** | Controle informal de chaves, sem registro |
| **Status** | Descontinuado em agosto de 2026, substituído pelo Trajeto |

---

## 📸 Preview

![Preview do Site](preview.png)

## 🎯 Sobre Este Repositório

Este repositório contém **apenas o site de apresentação** (showcase) do Controle de Veículos. O código-fonte original do sistema (backend + frontend) não está incluído — este projeto serve como vitrine pública explicando a arquitetura, decisões técnicas e funcionamento do sistema.

### O que o showcase apresenta

| Seção | Conteúdo |
|---|---|
| **Hero** | Apresentação animada com mockup interativo do dashboard da frota |
| **Sobre** | Problema resolvido, fluxo operacional, custódia rastreável, quiosque |
| **Funcionalidades** | 6 módulos: Reservas, Transferência, Liberação Direta, Quiosque, Relatórios, Segurança |
| **Fluxo Operacional** | Ciclo completo em 5 etapas com identificação de atores |
| **Stack Técnica** | Frontend, Backend e Deploy com descrições técnicas |
| **Perfis de Acesso** | Comparativo Colaborador vs Admin vs TI com lista de permissões |
| **Arquitetura** | Diagrama em camadas: Client → API Express → PostgreSQL/Supabase |
| **Destaques de Código** | 4 snippets reais comentados: transação atômica, JWT, PIN timing-safe, relatório |

---

## 🚀 Como Rodar

**Sem nenhuma dependência ou instalação.** Basta abrir o arquivo:

```bash
# Opção 1 — abrir direto no navegador
index.html  →  duplo clique ou arrastar para o browser

# Opção 2 — servidor local simples (recomendado para evitar CORS)
npx serve .
# ou
python -m http.server 8080
# ou
npx live-server
```

> Requer conexão com internet para carregar as CDNs (GSAP, highlight.js, Google Fonts).

---

## 🗂️ Estrutura do Projeto

```
Controle de Veiculos/
├── index.html       # Estrutura HTML completa — todas as seções
├── style.css        # Estilos, tema escuro/claro, responsividade
├── main.js          # Todas as animações GSAP + interatividade
└── README.md        # Este arquivo
```

**Zero dependências de build.** Nenhum `package.json`, `node_modules` ou passo de compilação.

---

## ⚙️ Tecnologias do Showcase

| Tecnologia | Versão | Uso |
|---|---|---|
| **GSAP 3** | 3.12.5 | Animações de entrada, stagger, ScrollTrigger, timeline do hero |
| **ScrollTrigger** | plugin GSAP | Revelação de seções ao rolar |
| **highlight.js** | 11.9.0 | Syntax highlighting nos snippets de código |
| **Google Fonts** | — | Outfit (texto) + JetBrains Mono (código) |
| **HTML5 / CSS3** | — | Variáveis CSS, grid, flexbox, dark mode via `data-theme` |
| **Vanilla JS** | ES2020+ | Tabs, scroll, tema, eventos |

> **Nota técnica:** todos os tweens usam `fromTo()` (não `from()`) porque os elementos começam com `opacity: 0` no CSS. O `gsap.from()` leria o valor atual do CSS como destino — resultando em animação de 0 → 0 (invisível). O `fromTo()` especifica explicitamente os dois estados.

---

## 🏗️ O Sistema Original

O showcase explica um sistema full-stack real com a seguinte stack:

### Frontend
- **React 18** + **Vite 5** — SPA com React Router v6 e rotas protegidas por perfil
- **GSAP 3** — transições de página e listas com stagger (`PageTransition`, `StaggerList`)
- **Axios** — cliente HTTP com interceptor JWT
- **React Hot Toast** — feedback de ações
- **PWA** — Service Worker registrado no boot, instala como app no celular

### Backend
- **Node.js** + **Express** — API REST modular (30+ endpoints)
- **JWT** + **bcryptjs** — autenticação stateless (12h), hash de senhas (salt 10)
- **pg (node-postgres)** — pool de conexões, prepared statements, transações
- **Helmet + express-rate-limit** — headers de segurança, anti brute-force no login
- **Multer** — upload de fotos em memória (limite 8MB)

### Banco de Dados
- **PostgreSQL (Supabase)** — 7 tabelas relacionais com índices por período/status
- **Supabase Storage** — bucket privado para fotos do quiosque (URLs assinadas)

### Deploy
- **Vercel** — frontend (SPA routing via `vercel.json`)
- **Render** — backend Node.js (via `render.yaml`, health em `/api/health`)

---

## 🔄 Fluxo Operacional do Sistema

```
 [Colaborador]            [Admin]               [Responsável]
      │                      │                       │
      ▼                      │                       │
Solicita veículo ──────────► │                       │
(finalidade, período)        │                       │
      │                      ▼                       │
      │              Aprova ou recusa                │
      │              (pode trocar veículo)           │
      │                      │                       │
      │                      ▼                       │
      │              Confirma entrega                │
      │              (grava KM inicial) ───────────► │
      │                      │                  Usa o veículo
      │                      │                       │
      │                      │              ┌─ Transfere chave? ─┐
      │                      │              │  evento auditável  │
      │                      │              └────────┬───────────┘
      │                      │                       │
      │                      ▼                       │
      │              Confirma devolução ◄────────────┘
      │              (KM final → KM rodado)
      │                      │
      │                      ▼
      │              Reserva finalizada ✓
      │              (KM do veículo atualizado)
```

### Status de Reserva

```
pendente ──► aprovada ──► em_uso ──► finalizada
   │             │           │
   │             │           └── (devolução vencida) ──► em_atraso ──► finalizada
   │             │
   │             └── cancelada (pelo dono)
   │
   └── recusada (pelo admin)

Liberação direta: nasce direto em "em_uso" (chave na hora, com registro)
```

---

## 👥 Perfis de Acesso

| Funcionalidade | Colaborador | Admin | TI |
|---|:---:|:---:|:---:|
| Solicitar reserva | ✅ | ✅ | ✅ |
| Cancelar a própria reserva | ✅ | ✅ | ✅ |
| Transferir responsabilidade | ✅ | ✅ | ✅ |
| Aprovar/recusar solicitações | ❌ | ✅ | ✅ |
| Confirmar entrega/devolução (KM) | ❌ | ✅ | ✅ |
| Liberação direta | ❌ | ✅ | ✅ |
| CRUD de veículos e motoristas | ❌ | ✅ | ✅ |
| Criar colaboradores | ❌ | ✅ | ✅ |
| Histórico e relatórios | ❌ | ✅ | ✅ |
| CRUD completo de usuários | ❌ | ❌ | ✅ |
| Resetar senha / bloquear usuário | ❌ | ❌ | ✅ |
| Logs de acesso (IP + horário) | ❌ | ❌ | ✅ |
| Auditoria de fotos do quiosque | ❌ | ❌ | ✅ |

---

## 🔒 Middleware de Autenticação

```javascript
const autenticar = asyncH(async (req, res, next) => {
  const header = req.headers.authorization || '';
  const token = header.startsWith('Bearer ') ? header.slice(7) : null;
  if (!token) return res.status(401).json({ error: 'Token nao informado' });

  let payload;
  try {
    payload = jwt.verify(token, process.env.JWT_SECRET);
  } catch {
    return res.status(401).json({ error: 'Token invalido ou expirado' });
  }

  // Busca o usuário a cada request: bloqueio tem efeito IMEDIATO
  const user = await db.prepare(
    'SELECT id, nome, email, role, bloqueado FROM usuarios WHERE id = ?'
  ).get(payload.id);
  if (!user)          return res.status(401).json({ error: 'Usuario nao encontrado' });
  if (user.bloqueado) return res.status(403).json({ error: 'Usuario bloqueado' });

  req.user = user;
  next();
});

// Guard composável — aceita N perfis
function requireRole(...roles) {
  return (req, res, next) => {
    if (!roles.includes(req.user?.role)) {
      return res.status(403).json({ error: 'Acesso negado para o seu perfil' });
    }
    next();
  };
}

// Composição nas rotas:
router.use(autenticar);                              // todas exigem login
router.post('/', requireRole('admin'), ctrl.criar);  // só admin
router.get('/logs', requireRole('ti'), ctrl.logs);   // só TI
```

---

## 📐 Arquitetura do Sistema

```
┌─────────────────────────────────────────────┐
│              CLIENT LAYER                   │
│                                             │
│   React 18 + Vite    GSAP 3    PWA (SW)     │
│   React Router v6    Axios     Hot Toast    │
│   Quiosque (tablet · PIN · câmera)          │
└──────────────────┬──────────────────────────┘
                   │ HTTPS + JWT Bearer / PIN Header
┌──────────────────▼──────────────────────────┐
│               API LAYER (Express)           │
│                                             │
│   Auth Middleware    30+ Endpoints REST     │
│   JWT Verify         /api/auth              │
│   Role Guard         /api/veiculos          │
│                      /api/reservas          │
│   Helmet · CORS      /api/usuarios          │
│   Rate Limit         /api/motoristas        │
│   Job de atrasos     /api/checkout   ...    │
└──────────────────┬──────────────────────────┘
                   │ pg Pool (SSL) / Supabase SDK
┌──────────────────▼──────────────────────────┐
│       DATA LAYER (PostgreSQL + Supabase)    │
│                                             │
│   PostgreSQL  (7 tabelas · transações)      │
│   Storage     (fotos do quiosque, privado)  │
│   Índices     (período · status · usuário)  │
└─────────────────────────────────────────────┘

Deploy:
  Frontend ──► Vercel  (auto-deploy via Git)
  Backend  ──► Render  (via render.yaml)
  Database ──► Supabase Cloud
```

---

## 🛡️ Destaques de Segurança

| Camada | Implementação |
|---|---|
| **Senhas** | bcrypt com salt 10 — nunca em texto plano |
| **Sessão** | JWT com expiração de 12h e secret ≥ 32 chars obrigatório em produção |
| **Bloqueio** | Verificado a cada request — efeito imediato mesmo com token válido |
| **Brute force** | Rate limit: 20 tentativas de login / 15 min por IP |
| **Quiosque** | PIN comparado com `crypto.timingSafeEqual()` (anti timing attack) + 60 req/min |
| **SQL Injection** | 100% prepared statements com placeholders |
| **Upload** | Multer em memória, limite 8MB, path sanitizado, bucket privado |
| **Headers** | Helmet + CORS restritivo por domínio em produção |
| **Auditoria** | Logs de login (IP + horário) + eventos de transferência imutáveis |

---

## 🎨 Design System

O showcase usa uma identidade própria inspirada no projeto original:

| Token | Valor | Uso |
|---|---|---|
| `--azul` | `#2356d6` | Cor primária, sidebar, botões |
| `--verde` | `#34d399` | Destaque, status em uso, números |
| `--bg` | `#f4f6fb` | Fundo da página |
| `--text` | `#1a2340` | Texto principal |
| `--success` | `#16a34a` | Status finalizada |
| `--danger` | `#dc2626` | Status em atraso, alerta |

**Dark mode** via `data-theme="dark"` no `<html>` com todas as variáveis redefinidas. Persistido em `localStorage`.

---

## 📄 Licença

Este projeto de showcase é de código aberto. O sistema original é proprietário.

---

<div align="center">
  <sub>Showcase estático · GSAP 3 + HTML/CSS/JS puro · Sem build necessário</sub>
</div>
