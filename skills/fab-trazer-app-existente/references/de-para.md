# De, para: cada peça do original e o lugar dela na Fabapp

Use na Fase 2 para montar a tabela do app. A coluna "Na Fabapp" segue o contrato em `fabapp-cli.md`; se o contrato
ao vivo (`fabapp_docs`) disser outra coisa, ele vence.

## Dados e banco

| No original | Na Fabapp |
|---|---|
| Tabela do Postgres, coleção do Firestore, modelo do Prisma | Um modelo em `fab.schema.json` |
| `supabase.from("x").select()` / `getDocs` | `collection("x").list({ filter, sort, limit })` |
| `.eq`, `.gt`, `.in`, `.ilike` | `filter` com `eq`, `gt`, `in`, `contains`, `starts` |
| `.insert`, `.update`, `.delete` | `create`, `update`, `remove`; em lote `bulkCreate` (até 200) |
| Junção (`select("*, customer(*)")`) | `ref` no filho chega expandido com `<campo>__label`; filhos por `filter` |
| `count`, `sum`, `avg` em SQL | Só `count(filtro)`. Soma e média no cliente sobre `list` paginado, ou numa função |
| Realtime, `onSnapshot` | `useLive(model, { filter, sort, limit })` |
| Política RLS, regra do Firestore | `access` do modelo, uma regra por ação |
| `unique`, índice, coluna gerada, gatilho, visão | Não existem. Duplicidade por `count` antes de criar; cálculo na tela ou em função |
| Filtro por `created_at` | Não filtra (ordenar pode). Declare um campo de data próprio |
| Tabela `profiles` | `appUser.fields` e `useAuth().updateProfile(...)` |
| Dados de exemplo em array ou `localStorage` | Modelo de verdade; os registros entram pelo caminho combinado com o dono |

## Login

| No original | Na Fabapp |
|---|---|
| Supabase Auth, Firebase Auth, NextAuth, Clerk | `useAuth()`: `login`, `signup`, `logout`, `user` |
| Link mágico ou código por e-mail | `email_code_login` em `fab.settings.json`, `sendEmailCode`/`loginWithEmailCode` |
| Middleware que protege rota | `<RequireAuth>` como rota de layout; `roles={[...]}` para papel |
| Tabela de papéis | `roles` no schema; `role:<slug>` no `access` |
| Senha dos usuários atuais | Não atravessa. Convite, código por e-mail ou redefinição |
| Login com Google ou outro provedor | Confira no contrato ao vivo o que o dono pode ligar no Studio; não prometa antes |

## Servidor

| No original | Na Fabapp |
|---|---|
| Rota de API, server action, edge function | `functions/<nome>.ts` + `fab.functions.json`; no app, `callFunction("nome", payload)` |
| Renderização no servidor (SSR, `getServerSideProps`, componentes de servidor) | Não existe. Vira página React que busca pelo SDK; SEO por `seo.pages` e `<FabHead>` |
| `next/link`, `next/navigation`, `next/image` | `Link` e `useNavigate` do React Router; imagem de dado pelo campo do registro |
| `process.env.X` | Não existe. Segredo nunca vai no código: a integração é conectada pelo dono no Studio |
| Tarefa agendada (cron) | Automação `schedule` (`hourly` ou `daily`, só `notify`). Hora exata ou lógica: não tem equivalente direto |
| Fila, worker, websocket próprio, processo sempre ligado | Não existe |
| Chamada a API de terceiro com chave secreta | `integrations.call`/`callConnector` dentro de uma função, com a integração conectada no Studio |

## Pagamento, e-mail, arquivos

| No original | Na Fabapp |
|---|---|
| Stripe Checkout para assinatura | `useSubscribe()` e `<SubscribeGate>`; o dono conecta o gateway no Studio |
| Stripe Checkout para compra avulsa | `useCheckout()` com `items: [{ model_id, record_id }]` |
| Webhook de pagamento próprio | Não se reescreve: a plataforma confirma o pagamento |
| Liberar conteúdo pago no cliente | `useEntitlement`, `<RequirePlan>`; nunca no cliente |
| Resend, SendGrid, Nodemailer | `notify("email", ...)` ou automação `notify` (texto puro) |
| Storage (bucket) para upload de usuário | `uploadFile`, `ImageUpload`, `FileUpload`; guarde a `url` no campo |
| Imagens do projeto em `public/` ou `src/assets` | `public/` do workspace e `fabapp upload`; no código, `import assets from "@/cdn-assets.json"` e `assets["/caminho.png"]`. O caminho solto (`src="/logo.png"`) funciona no `dev` e quebra no ar |
| OpenAI ou outra IA chamada do app | `invokeLLM`, `generateImage`, `extractData` (créditos de integração do dono) |
| Google Analytics, pixel, chat, banner de cookies | Cards que o dono liga no Studio; tire o snippet do código |

## Interface

| No original | Na Fabapp |
|---|---|
| `tailwind.config` com cores e fontes | `theme` em `fab.config.json`; no código, só tokens (`bg-primary`, `text-foreground`) |
| Cor em hex ou `text-gray-*` no JSX | Token correspondente; texto na cor da marca é `text-primary-text` |
| shadcn/ui próprio | O kit em `@/components/ui/*` (já é shadcn); componente que falta vem para `src/components/` |
| `<input type="date">`, `window.confirm`, `alert` | `<DatePicker>`, `ConfirmDialog`, `toast` do `sonner` |
| `<img src="https://...">` externo | Imagem do projeto em `public/`, lida por `cdn-assets.json`; decorativa em `<AppImage>`; de dado pelo campo do registro |
| Plugin de build, `postcss.config`, `vite.config` | Não rodam. Só os plugins da lista fechada do contrato, declarados no `package.json` |
| Pacote só de Node ou com binário nativo | Não serve no navegador. Se era do servidor, vai para a função, quando o contrato permitir |

## Sem equivalente: diga ao dono

SSR; banco SQL com junção, visão ou gatilho; unicidade garantida pelo banco; tarefa em hora exata; fila e processo
sempre ligado; websocket próprio; modo offline; senha dos usuários atuais; assinaturas ativas no gateway antigo;
PayPal, PagSeguro, Asaas e Cielo como gateway; emissão de nota fiscal.
