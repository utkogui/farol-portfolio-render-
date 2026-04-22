# Farol — Portfolio (estático para Render)

Repositório **só com o site exportado** (HTML, `_next/`, `assets/`, `brand-matilha/`). Não inclui código-fonte Next.

## Onde está esta pasta

No monorepo Farol, `farol-portfolio-render` fica **ao mesmo nível** que `farol-portfolio` (não é subpasta dela).

Se estiveres dentro de `farol-portfolio`:

```bash
cd ../farol-portfolio-render
```

## Criar o repositório Git

Na raiz desta pasta (`farol-portfolio-render`):

```bash
git init
git add .
git commit -m "Portfolio Farol — site estático"
```

Cria o repositório vazio no GitHub/GitLab e liga o remoto:

```bash
git remote add origin https://github.com/SEU_USUARIO/farol-portfolio-render.git
git branch -M main
git push -u origin main
```

## Deploy no Render (Static Site)

1. No [Render](https://dashboard.render.com): **New +** → **Static Site**.
2. Liga o repositório que acabaste de criar.
3. Configuração sugerida:
   - **Root Directory**: *(vazio — raiz do repo)*
   - **Build Command**: deixa vazio ou `true` (os ficheiros já estão prontos).
   - **Publish directory**: `.` (ponto = raiz do repositório)

Se usares **Blueprint** a partir deste repo, o ficheiro `render.yaml` na raiz cria o Static Site automaticamente ao conectar o repositório.

## Atualizar o site

O script **`preparar-render`** está no projeto **`farol-portfolio`** (ao lado desta pasta), **não** aqui — esta pasta não tem `package.json`.

Estás **dentro** de `farol-portfolio-render`? Corre:

```bash
cd ../farol-portfolio && npm run preparar-render
```

Isto regera `farol-portfolio-publico` e volta a copiar tudo para `farol-portfolio-render/`.

Depois volta aqui (`cd ../farol-portfolio-render`), faz `git add`, `commit` e `push`.
