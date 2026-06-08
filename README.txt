Sacha Farias — Link da Bio
===========================

COMO PUBLICAR NO VERCEL (arrastar e soltar, ~1 min, sem GitHub)
----------------------------------------------------------------

1.  Acesse  https://vercel.com  e faça login (pode entrar com Google/e-mail — grátis).

2.  No topo, clique em  "Add New..."  →  "Project".

3.  Você verá a opção de importar do GitHub. IGNORE.
    Procure o link/botão  "deploy a template"  ou  "Browse All Templates".
    >>> O jeito MAIS fácil é o item 4 abaixo (sem precisar de projeto).

JEITO MAIS FÁCIL — VERCEL CLI no navegador NÃO é necessário. Use o drag-and-drop:

   a) Acesse  https://vercel.com/new
   b) Role até "Deploy" e escolha importar.
      Se não aparecer arrastar pasta, use a alternativa abaixo 👇

ALTERNATIVA INFALÍVEL (recomendada) — sem GitHub, 100% arrastar:
   • O Vercel mudou e às vezes esconde o drag-and-drop.
   • Use então:  https://app.netlify.com/drop  (Netlify) — MAS você disse que
     os créditos acabaram. Então no Vercel o caminho certo é o GitHub (passo abaixo)
     OU instalar o Vercel CLI.

CAMINHO SIMPLES NO VERCEL (recomendado de verdade):
----------------------------------------------------------------
1.  Crie uma conta grátis no GitHub (github.com) — leva 1 min.
2.  No GitHub, clique no "+" no topo → "New repository" → nome "bio" → Create.
3.  Na página do repositório, clique "uploading an existing file".
4.  Arraste TODOS os arquivos desta pasta (index.html, orcamento.html,
    servicos.html, os .css e a pasta assets) e clique "Commit changes".
5.  Vá em  https://vercel.com/new  → "Import" o repositório "bio" → "Deploy".
6.  Pronto! Vercel te dá uma URL tipo  https://bio-xxxx.vercel.app

LIGAR SEU DOMÍNIO (links.sachafariasdesigner.com):
----------------------------------------------------------------
1.  No Vercel, abra o projeto → Settings → Domains → Add.
2.  Digite:  links.sachafariasdesigner.com
3.  Vercel mostra um registro CNAME. Copie o valor.
4.  Na Hostinger: hPanel → Domínios → DNS → adicione um registro:
       Tipo: CNAME   Nome: links   Aponta para: (o valor que o Vercel deu)
5.  Em alguns minutos seu link funciona com cadeado (HTTPS) automático.

ESTRUTURA DA PASTA
----------------------------------------------------------------
  index.html         → o cartão principal (link da bio)
  orcamento.html     → formulário de briefing → WhatsApp
  servicos.html      → página de serviços
  colors_and_type.css, bio-suite.css → estilos
  vercel.json        → config (deixa as URLs limpas)
  assets/            → a logo

PRA TROCAR LINKS NO FUTURO
----------------------------------------------------------------
  Abra index.html, procure o bloco "EDITE AQUI" no final do arquivo
  e mude só o que estiver entre aspas.
