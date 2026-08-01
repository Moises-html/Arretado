# Arretado — Guia de Configuração

Este projeto usa **Firebase Realtime Database + Authentication** para os dados
(usuários, posts, mensagens, notificações etc.) e **Supabase Storage** para
arquivos (fotos, vídeos, avatares).

## 1. Configurar o Firebase

1. Acesse https://console.firebase.google.com e crie um projeto.
2. Vá em **Build > Authentication > Sign-in method** e ative:
   - **E-mail/senha**
   - **Google** (para o botão de login com Google funcionar)
3. Vá em **Build > Realtime Database** e clique em **Criar banco de dados**
   (escolha a localização mais próxima de você).
4. Ainda no Realtime Database, vá na aba **Regras** e cole o conteúdo do
   arquivo `firebase.rules.json` (na raiz deste projeto). Isso protege os
   dados para que cada usuário só edite o que é seu.
5. Vá em **Configurações do projeto** (ícone de engrenagem) > role até
   **Seus apps** > clique no ícone `</>` para criar um app Web.
6. Copie o objeto `firebaseConfig` gerado e cole em:
   `js/config/firebase-config.js` (substitua os textos
   `COLE_AQUI_...`).

## 2. Configurar o Supabase

1. Acesse https://supabase.com e crie um projeto.
2. Em **Project Settings > API**, copie a **Project URL** e a chave
   **anon public**. Cole em `js/config/supabase-config.js`.
3. Vá em **Storage** e crie os seguintes buckets, marcando **Public bucket**
   em cada um:
   - `avatars` (fotos de perfil)
   - `capas` (fotos de capa)
   - `posts` (fotos/vídeos do feed)
   - `stories` (stories)
   - `shorts` (vídeos curtos)
   - `mensagens` (anexos do chat)

Pronto — com essas duas configurações o site fica 100% funcional: cadastro,
login (e-mail/senha e Google), publicações com foto/vídeo, curtidas,
comentários, stories, perfil editável, mensagens em tempo real, notificações,
solicitações de amizade e shorts.

## O que foi implementado

- **Autenticação real** (cadastro, login, login com Google, recuperar senha,
  trocar senha, logout) — `js/modules/auth.js` e `auth-guard.js`
- **Feed**: criar post com texto/foto/vídeo, curtir, comentar, excluir —
  `js/modules/posts.js`
- **Stories**: enviar e visualizar (expiram em 24h) — `js/modules/stories.js`
- **Perfil**: editar foto de perfil, capa e bio; galeria com suas
  publicações; contadores de seguidores/seguindo — `js/modules/perfil-data.js`
- **Mensagens**: chat em tempo real, busca de pessoas, envio de anexos —
  `js/modules/mensagem-data.js`
- **Notificações**: curtidas/comentários geram notificação real; pedidos de
  amizade com Confirmar/Excluir — `js/modules/notificacao-data.js`
- **Shorts**: upload de vídeo curto, grade "Em Alta" (mais curtidos) e
  "Novos" (mais recentes) — `js/modules/short-data.js`
- **Explorar**: grade com todas as fotos/vídeos publicados —
  `js/modules/explorar-data.js`
- **Live**: chat ao vivo em tempo real de verdade — `js/modules/live-data.js`

## Limitações importantes (seja honesto sobre isso)

- **Transmissão ao vivo (vídeo)**: Firebase e Supabase não fazem streaming
  de vídeo ao vivo (isso exige um serviço à parte, como Mux, Agora, LiveKit
  ou um servidor RTMP). O vídeo mostrado em `live.html` é apenas uma
  demonstração; **o chat da live, porém, é 100% real** e funciona em tempo
  real entre os usuários.
- Alguns painéis de exemplo nas barras laterais (ex: "Publicação Recente",
  pré-visualização de mensagens/shorts na home) continuam com conteúdo de
  demonstração estático — eles são decorativos e não fazem parte do pedido
  original de funcionalidade principal. Se quiser que também fiquem
  dinâmicos, é só pedir.
- A página de "Configurações" tem apenas os itens de **Modo escuro** e
  **Senha e Segurança** conectados a ações reais; os demais itens (Idioma,
  Pagamentos, Privacidade etc.) continuam como links de exemplo, pois exigem
  telas próprias que não existiam no projeto original.
- O perfil, por enquanto, mostra apenas os dados do **usuário logado** (não
  há ainda uma página para visitar o perfil de outra pessoa).

## Estrutura dos dados no Realtime Database

```
users/{uid}: { nome, usuario, email, bio, avatar, capa, seguidores, seguindo }
posts/{id}: { autorId, texto, midiaUrl, midiaTipo, likes, comentarios }
stories/{id}: { autorId, midiaUrl, midiaTipo, criadoEm }
shorts/{id}: { autorId, videoUrl, likes, criadoEm }
conversas/{id}/mensagens/{id}: { remetenteId, texto, midiaUrl, criadoEm }
notificacoes/{uid}/{id}: { tipo, deUid, deNome, deAvatar, criadoEm }
solicitacoes/{uid}/{deUid}: { nome, criadoEm }
live-chat/geral/{id}: { autorId, autorNome, texto, criadoEm }
```
