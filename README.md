# ZAPGRAM Pro (Fase 2) — Mensageiro Real com Supabase

Arquitetura profissional modular (zero build necessário para publicar no GitHub Pages) com **banco de dados PostgreSQL**, **autenticação real**, **histórico offline**, **upload de mídia na nuvem (Supabase Storage)**, **presença online / digitando** e **chamadas de voz WebRTC**.

## 🚀 Configuração em 3 Minutos (100% Gratuito)

1. **Crie um projeto no Supabase:**
   - Acesse [supabase.com](https://supabase.com) → **New Project** (plano Free).
2. **Execute o banco de dados:**
   - No painel do Supabase, vá em **SQL Editor → New Query**.
   - Cole todo o conteúdo de `supabase/schema.sql` e clique em **Run**.
   - *(Opcional para facilitar cadastro sem esperar e-mail)*: em **Authentication → Providers → Email**, desative **Confirm email** e clique em **Save**.
3. **Conecte o ZAPGRAM Pro:**
   - No Supabase, vá em **Project Settings → API** e copie:
     - **Project URL** (`https://xxxx.supabase.co`)
     - **anon public key** (`eyJhbGci...`)
   - Você pode colar essas duas informações direto na tela inicial do app **ou** gravá-las em `js/config.js` antes de subir para o GitHub Pages.
4. **Convide sua esposa / família:**
   - Após criar sua conta e entrar, clique em **⚙️ → 📋 Copiar Link de Convite**.
   - Envie o link para a outra pessoa: ela cria a própria conta com e-mail, senha e `@usuario`, e vocês já podem conversar (inclusive com entrega offline garantida!).
