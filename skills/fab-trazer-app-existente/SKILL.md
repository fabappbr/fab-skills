---
name: fab-trazer-app-existente
description: "Para trazer à Fabapp AI, pelo terminal (CLI @fabappai/cli), um app que JÁ EXISTE fora dela: repositório do GitHub, ZIP, projeto do Lovable, Bolt, v0, Replit ou Base44, app em Next.js ou Vite, com Supabase, Firebase ou dados de exemplo no código. Faz o inventário do original, mostra ao dono o que muda e o que não atravessa, reconstrói sobre a plataforma (dados com regra de acesso, login, telas, funções, imagens e registros) e confere tela por tela contra o original. Use SEMPRE que o dono disser 'importar meu app', 'importar do GitHub', 'subir esse ZIP', 'migrar para a Fabapp', 'trazer meu projeto', 'tirar do Supabase', 'sair da Vercel', 'sair do Lovable', 'meu app só roda no localhost', 'publicar esse repositório'. Use também quando a pasta tiver um projeto que não é da Fabapp (package.json com next, vite, supabase ou firebase e nenhuma pasta .fabapp) e o dono pedir para publicar. Não use para app que já nasceu na Fabapp: para esse, fabapp link e fabapp pull bastam."
license: MIT
metadata:
  author: Equipe Fabapp
  version: 1.0.0
  title: Trazer App Existente
  edition: terminal
---

# Trazer App Existente

Traz para a Fabapp um app que foi escrito fora dela, sem perder tela, dado nem regra pelo caminho, e sem prometer o
que a plataforma não faz.

**Primeiro movimento.** Siga a seção "Primeiro movimento" de `references/fabapp-cli.md` (Node, `status`, login,
contrato ao vivo), com UMA diferença: não rode `fabapp create` ainda. O projeto só é criado na Fase 3, depois de o
dono aprovar o plano. Leia `DECISOES.md` na raiz, se existir.

**O contrato ao vivo vence.** Onde esta skill e `fabapp_docs` (ou `https://api.fabapp.ai/llms-full.txt`) discordarem
sobre a plataforma, siga a documentação ao vivo e avise o dono em uma linha.

**Duas mãos.** Enquanto você traz o app pelo CLI, o dono não pede mudanças no mesmo app pela IA do Studio.

## O que é trazer um app

**Não é copiar arquivos.** A Fabapp não roda o servidor do original, nem o banco dele, nem o build dele. Ela roda
um app React no navegador sobre o backend da plataforma: dados com regra de acesso, login, arquivos, pagamentos,
funções e hospedagem já prontos. Trazer um app é **reconstruir o mesmo produto sobre esse backend**, com o original
aberto ao lado como referência.

O que isso dá ao dono: ele para de cuidar de banco, autenticação, chave de API, servidor e deploy. O que isso
custa: tudo o que o original fazia no servidor muda de lugar, e algumas coisas não têm equivalente. Dizer isso
ANTES de construir é metade do trabalho.

## As três leis

1. **Inventário antes de código.** Nenhum arquivo é escrito na Fabapp antes de existir o `MIGRACAO.md` com as telas,
   os dados, o login, o servidor e as integrações do original, e de o dono aprovar o que muda.
2. **O original é a referência, não a sua memória.** Cada tela é reconstruída com o arquivo original aberto. Não
   resuma uma tela de cabeça: leia o JSX, os textos, os campos, os estados. Texto do dono atravessa igual, letra por
   letra, no idioma em que está.
3. **Nada inventado, nada escondido.** O que não atravessa entra na lista "ficou de fora" e é dito ao dono. Nunca
   troque em silêncio uma função que faltou por um botão que não faz nada, nem preencha com dado fictício o que o
   original buscava de um serviço.

## Fase 0. Ter o original em mãos

- **Pasta local:** é o caso comum, o dono já está nela. Trabalhe numa pasta NOVA para o projeto Fabapp (por exemplo
  `../<nome>-fabapp`) e deixe o original intacto, só para leitura.
- **GitHub:** `git clone` numa pasta ao lado. Repositório privado usa a credencial que o dono já tem na máquina;
  nunca peça token no chat.
- **ZIP:** descompacte numa pasta ao lado.
- **Rode o original, se der** (`npm install`, `npm run dev`). Ver o app funcionando vale mais que ler o código. Se
  não rodar por falta de chave ou de banco, siga pelo código e diga ao dono que a conferência visual vai depender
  dele.
- **Segredos ficam onde estão.** Não leia em voz alta, não copie e não leve para a Fabapp nada de `.env`, chave de
  API, `service_role` do Supabase, senha ou token. O `fabapp deploy` para quando acha uma chave secreta no código.
  Anote só QUE a integração existe e para que serve.

## Fase 1. Inventário (`MIGRACAO.md`)

Crie `MIGRACAO.md` na raiz da pasta do projeto Fabapp (fora de `.fabapp/`, não viaja no deploy). É o documento de
trabalho da migração inteira e o que permite retomar em outra sessão. Preencha lendo o código, não supondo:

| Seção | O que levantar | Onde costuma estar |
|---|---|---|
| **Pilha** | framework, roteador, biblioteca de UI, gerenciador de estado | `package.json`, `vite.config`, `next.config` |
| **Telas** | cada rota, o arquivo dela, se é pública ou exige login, e para qual papel | `src/App.tsx`, `src/routes`, `app/**/page.tsx`, `pages/` |
| **Navegação** | menu, abas, cabeçalho, rodapé, a casca comum | `Layout`, `Sidebar`, `Navbar` |
| **Dados** | cada tabela ou coleção, campos, tipos, relações | `supabase/migrations/*.sql`, `types/database.ts`, `schema.prisma`, `drizzle`, interfaces TypeScript, arrays de exemplo |
| **Regras de acesso** | quem lê e quem grava cada tabela | políticas RLS (`create policy`), regras do Firestore, checagens no código |
| **Login e papéis** | método (senha, link, Google), papéis, onde o papel é guardado | `auth`, `profiles`, `user_roles`, middleware |
| **Servidor** | rotas de API, server actions, edge functions, tarefas agendadas, webhooks | `app/api`, `pages/api`, `supabase/functions`, `functions/`, `vercel.json` |
| **Integrações** | pagamento, e-mail, WhatsApp, mapas, IA, analytics | dependências e chamadas `fetch` |
| **Arquivos** | imagens do projeto, uploads de usuário, onde ficam guardados | `public/`, `src/assets`, buckets de storage |
| **Marca** | cores, fontes, raio, modo claro ou escuro | `tailwind.config`, `index.css`, `globals.css` |
| **Idioma e moeda** | idioma dos textos, formato de data e dinheiro | os próprios textos |
| **Registros** | quantos registros reais existem e onde (banco de produção, planilha, arrays no código) | pergunte ao dono |

Feche o inventário com três números que o dono entende: **quantas telas, quantas tabelas, quantas funções de
servidor.**

## Fase 2. O que muda, dito antes

Monte a tabela "de, para" do app usando `references/de-para.md`, que traz o equivalente na Fabapp de cada peça
comum (Supabase, Firebase, Next.js, Stripe, cron, storage) e o que NÃO tem equivalente. Depois apresente ao dono, em
português simples, três listas curtas:

- **Vem igual:** as telas, os textos, a navegação, a marca, os dados.
- **Vem de outro jeito:** o que muda de lugar (por exemplo: "as regras de quem vê o quê saem do banco e viram regras
  de acesso do modelo", "a cobrança passa a usar o pagamento da plataforma, que você conecta no Studio").
- **Não vem:** o que a plataforma não faz, com a alternativa quando houver.

Pergunte o que só o dono sabe, com opções: os registros reais vêm junto ou o app começa vazio? Os usuários atuais
precisam continuar entrando? O domínio vai apontar para a Fabapp? **Espere o sim antes de construir.** Grave a
decisão em `DECISOES.md`.

### O que pede uma conversa antes de seguir

- **Senhas não atravessam.** Nenhuma plataforma entrega a senha dos usuários. Eles entram de novo por convite, por
  código no e-mail (`email_code_login`) ou redefinindo a senha. Diga isso cedo.
- **Servidor pesado.** Fila, websocket próprio, processo que fica ligado, banco com SQL complexo (junções, visões,
  gatilhos) ou renderização no servidor não têm equivalente direto. Função de backend da Fabapp responde em até 30
  segundos e não guarda estado. Se o coração do app é isso, diga que a Fabapp não é o lugar dele, em vez de entregar
  uma versão que finge.
- **Unicidade, índice e campo calculado** não existem no schema. A checagem de duplicidade vira código
  (`count({ email })` antes de criar) e o campo calculado vira cálculo na tela ou numa função.

## Fase 3. Construir, nesta ordem

A ordem importa porque cada passo é escrito contra o anterior.

1. **Projeto.** `fabapp create "<Nome>"` na pasta nova, `fabapp pull`, `fabapp dev`.
2. **Dados e acesso** (`fab.schema.json`, depois `fabapp push`). Um modelo por tabela de aplicação; deixe de fora as
   tabelas da plataforma antiga (usuários de auth, tokens, migrações). Use a skill `fab-modelo-de-dados` se estiver
   instalada. Regras:
   - Tipos pela lista fechada do contrato. `uuid` de chave estrangeira vira `ref` no FILHO; `text[]` vira `list`;
     `jsonb` vira `json` (só objeto); coluna de `check (... in (...))` ou enum do Postgres vira `enum`.
   - **Cada política RLS vira uma regra de `access`, ação por ação.** `auth.uid() = user_id` é `owner` ou
     `{"owner_field": "user_id"}`; política por papel é `role:<slug>`; `using (true)` num SELECT é `public`. Tabela
     sem política de escrita para anônimo nunca ganha `create: "public"`. Na dúvida, feche: errar fecha, não vaza.
   - Perfil do usuário (`profiles`) NÃO vira modelo: os campos extras vão em `appUser.fields`.
   - Quando um modelo do original é uma peça pronta da plataforma (chat, agendamento, avaliações, planos e pedidos),
     use o id canônico do contrato, senão a peça não funciona.
   - Papéis do original viram `roles`, com o mesmo nome que o dono usa.
3. **Marca** (`apps/<slug>/fab.config.json`, `fabapp push`). Leve as cores do original para o `theme` em hex, as
   fontes pelo nome do Google Fonts e o raio em px. No código, cor só por token: todo `bg-[#...]`, `text-gray-900` e
   variável CSS própria do original é trocado pelo token correspondente.
4. **Imagens, antes das telas.** Copie as imagens do projeto para `public/` do workspace, com o mesmo caminho do
   original, e rode `fabapp upload`: ele envia cada uma ao armazenamento da plataforma e cria `src/cdn-assets.json`,
   que guarda o endereço público pela chave do caminho. **Imagem em `public/` não vai no build:** o `fabapp dev`
   mostra `<img src="/logo.png">` funcionando e o app publicado mostra quebrado. Toda tela lê pelo mapa:
   `import assets from "@/cdn-assets.json"` e `src={assets["/logo.png"]}`. Faça isto antes das telas porque o arquivo
   só existe depois do primeiro envio, e sem ele o `tsc` acusa o import. Até 10 MB cada, em png, jpg, gif, webp ou
   avif. Fonte e vídeo não sobem por aí: fonte vem do tema, vídeo o dono envia no Studio. SVG é texto e pode ficar
   em `src/`.
5. **Casca e rotas.** `src/routes.tsx` com todas as rotas do inventário, as privadas dentro de `<RequireAuth>` e o
   login em `<GuestOnly>`. Uma navegação só. Telas de login e cadastro são reescritas sobre `useAuth()`.
6. **Telas, uma por vez.** Para cada linha da seção Telas: abra o arquivo original, reconstrua em `src/pages/`,
   troque o acesso a dados pelo SDK (`collection`, `useLive`), os componentes pelo kit (`@/components/ui/*`) e
   marque a linha no `MIGRACAO.md`. Componente próprio do original que o kit não tem vem junto para
   `src/components/`. Mantenha estados de carregando, vazio e erro; se o original não tinha, acrescente.
7. **Servidor.** Cada rota de API ou edge function que sobrou vira `functions/<nome>.ts` com entrada em
   `fab.functions.json`. Lembre que `ctx.collection()` ignora o `access`: a função confere `ctx.user`. O que era
   webhook de pagamento NÃO é reescrito (a plataforma confirma o pagamento). O que era tarefa agendada vira automação
   `schedule` quando for só aviso, ou fica na lista "não vem" quando precisava de hora exata.
8. **Registros.** Veja a seção seguinte.

Depois de cada passo de código, `npx tsc -b` dentro de `.fabapp/workspace`. Erro local é de graça.

## Registros: três caminhos, escolha com o dono

O token do CLI escreve definição e código, não registros. Para os dados reais atravessarem:

1. **Conector da Fabapp com acesso aos registros.** O dono adiciona a Fabapp como conector no assistente, pelo
   endereço mostrado no Studio em **Assistentes conectados**, e marca a permissão de alterar os registros. Aí você
   tem `fabapp_create_records` (lotes, tudo ou nada) e `fabapp_query_records`. É o caminho para volumes pequenos e
   médios. Cuidado: são dados REAIS, e as automações do app disparam para cada registro criado. Crie os registros
   antes de escrever as automações, ou avise o dono.
2. **Planilha no Studio.** Exporte cada tabela do original em CSV e o dono importa na aba de dados. É o caminho para
   volume grande.
3. **Tela de importação no próprio app**, com `<CsvImport/>`, usada pelo dono logado como admin.

Em qualquer caminho:

- **Pais antes dos filhos.** Um `ref` guarda o id NOVO do registro apontado. Crie os pais, guarde o mapa "id antigo,
  id novo" e só então crie os filhos.
- **Dono do registro.** O conector não preenche campo de dono sozinho e não enxerga os usuários do app: registro
  criado sem o dono no corpo fica SEM dono, e num modelo com `access: owner` ninguém o vê. A ordem é: (1) os usuários
  entram primeiro; (2) você obtém o mapa "e-mail, id novo", por uma tela de administração temporária que lista
  `admin.listUsers()` (exige `users.read`) ou pedindo ao dono a lista de usuários do Studio; (3) cada registro vai
  com o id novo no campo de dono. Sem o mapa, não importe registros de modelos com dono: diga ao dono o que falta.
- **Usuários.** O dono convida pelo Studio, ou o app usa `admin.createUsers`/`admin.invite`. Sem senha antiga.
- `plan`, `subscription` e `order` não se escrevem: assinatura ativa no gateway antigo não atravessa como registro.
- Dado de exemplo que estava num array no código (`mock-data.ts`) só vira registro se o dono quiser. Pergunte.
- Dado pessoal de cliente nunca vai para `MIGRACAO.md`, `DECISOES.md` nem para o chat além do necessário.

## Fase 4. Conferir contra o original

Use `fab-verificar-antes-de-entregar` se estiver instalada. Além dela, o que é próprio de uma migração:

- **Tela por tela, lado a lado.** Original e `fabapp dev` abertos, mesma rota, no celular e no desktop. Confira:
  mesma informação, mesmos textos, mesmas ações, mesma ordem. Marque cada linha do `MIGRACAO.md` como `igual`,
  `mudou (por quê)` ou `ficou de fora (por quê)`. Nenhuma linha fica em branco.
- **Cada papel.** Entre como cada papel do inventário e confirme que vê o que via e NÃO vê o que não via. É aqui
  que uma regra de acesso traduzida errado aparece.
- **Contagem e dono.** Registros por modelo batem com o original, e um usuário comum (não admin) entra e vê os
  registros DELE. A contagem sozinha passa mesmo com todos os registros sem dono.
- **Busca no código** por restos: `supabase`, `firebase`, `process.env`, `next/`, `localhost`, `fetch("/api`.
  Cada ocorrência é uma tela que ainda fala com o backend antigo. Busque também caminho de imagem solto
  (`src="/`, `url(/`, `import ... from "./assets/`): cada um é uma imagem que some no ar.
- `npx tsc -b`, `npx vite build`, `fabapp push`, `fabapp deploy` até `✓ Live: <url>`, e as rotas no ar.

## Fase 5. Entregar ao dono

Relate em português simples, só o que você conferiu:

1. **O endereço do app no ar.**
2. **O que veio:** os três números do inventário, agora na Fabapp.
3. **O que veio de outro jeito** e **o que ficou de fora**, com o motivo de cada um.
4. **O que é dele fazer no Studio:** conectar pagamento, e-mail ou WhatsApp; importar os registros, se ficou com
   ele; convidar os usuários; apontar o domínio; enviar vídeos.
5. **O que desligar no serviço antigo, e quando:** só depois de ele mesmo conferir o app novo. Nunca desligue,
   apague ou cancele nada do original por conta própria.

## Armadilhas

- **"Vou só copiar a pasta `src`."** Não compila: o original importa um cliente de banco, rotas de servidor e
  configuração de build que não existem aqui. Reconstrua tela por tela.
- **Manter o Supabase "por enquanto".** Um app na Fabapp que fala com o banco antigo carrega uma chave no código,
  fica sem regra de acesso da plataforma e o deploy acusa a chave. Ou o dado atravessa, ou o app não veio.
- **Traduzir RLS de cabeça.** Leia cada `create policy`. Uma política esquecida vira dado exposto ou tela vazia.
- **Repositório enorme numa sessão só.** Acima de umas 15 telas, trabalhe em lotes e use o `MIGRACAO.md` como
  ponto de retomada: quem abrir a próxima sessão lê o arquivo e continua da primeira linha sem marca.
- **Melhorar enquanto traz.** Redesenho, função nova e troca de texto ficam para depois da entrega. Misturar os dois
  impede o dono de conferir se o app que chegou é o app que ele tinha.
