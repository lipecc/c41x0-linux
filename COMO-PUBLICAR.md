# Como publicar o repositório C41X0 no GitHub Pages

Este diretório (`site/`) é o **conteúdo raiz** do site/repositório APT.
A URL final é:

> **https://lipecc.github.io/c41x0-linux/**

Repositório do projeto: **https://github.com/lipecc/c41x0-linux**

> **Não envie a pasta `site/` para dentro do repositório.** Envie o
> **conteúdo** dela (`index.html`, `dists/`, `pool/`, …) para a **raiz** da
> branch publicada. O `index.html` usa caminhos relativos, então funciona
> tanto em `https://lipecc.github.io/c41x0-linux/` quanto aberto localmente.

## O que está aqui (e o que não está)

| Grupo | Onde fica | Como sobe |
|---|---|---|
| 8 pacotes pequenos (≤ 2 MB) | `pool/main/<letra>/<pacote>/*.deb` | upload pelo navegador |
| Índices APT e assinatura | `dists/`, `c41x0-archive-keyring.*` | upload pelo navegador |
| Páginas | `index.html`, `pesados.html`, `404.html`, `robots.txt` | upload pelo navegador |
| **2 pacotes grandes** | **GitHub Releases** (fora de `site/`) | anexar na Release `v1.0.0` |

Os dois pacotes grandes são:

- `aurora-player_1.1.1_amd64.deb` (~76 MiB)
- `c41x0-branding_1.0.0_all.deb` (~58 MiB)

O upload do navegador do GitHub aceita no máximo **25 MiB por arquivo**.
Por isso eles não estão em `pool/`. Eles aparecem em `pesados.html` e
`pesados.json`, com link, tamanho e SHA256.

> **O APT não baixa assets de Release.** Testamos em container: o campo
> `Filename:` do `Packages` é sempre relativo à raiz do repositório; quando
> recebe uma URL absoluta, o `apt` concatena a URL do repositório e devolve
> **404** (`.../repo/http://github.com/...`). Então esses dois pacotes são
> **download manual** e **não** entram em `apt update`/`apt upgrade`.
> O restante do sistema é atualizado normalmente pelo APT.

## Caminho A — publicar pelo navegador (branch `gh-pages`)

O GitHub Pages só publica branch em `/` (root) ou `/docs`. Como o repositório
principal tem código, use uma branch separada só com o site.

1. Abra **https://github.com/lipecc/c41x0-linux**.
2. Clique no seletor de branch (canto superior esquerdo) → **View all
   branches** → **New branch**.
3. Nome: **`gh-pages`**. Origem: **`main`**. Clique em **Create branch**.
4. Troque para a branch **`gh-pages`** (o seletor no topo).
5. Clique em **Add file → Upload files**.
6. Arraste **o conteúdo** de `site/` — não a pasta em si:
   - `index.html`
   - `pesados.html`
   - `pesados.json`
   - `404.html`
   - `robots.txt`
   - `COMO-PUBLICAR.md`
   - `c41x0-archive-keyring.gpg`
   - `c41x0-archive-keyring.asc`
   - `dists/` (a pasta inteira, com `c41x0-stable/` e `c41x0-edge/`)
   - `pool/` (a pasta inteira, com os 8 `.deb`)
7. Escreva uma mensagem (ex.: `site: repositório APT v1.0.0`) e clique em
   **Commit changes**.
8. Crie o `.nojekyll` (arquivo oculto, não dá para arrastar):
   **Add file → Create new file** → nome **`.nojekyll`** →
   conteúdo `# impedir o Jekyll de processar dists/ e pool/` →
   **Commit changes**.
9. Ative o Pages: **Settings → Pages → Build and deployment**.
   - **Source:** `Deploy from a branch`
   - **Branch:** `gh-pages` — pasta **`/ (root)`**
   - **Save**.
10. Aguarde 1–3 minutos. Abra **https://lipecc.github.io/c41x0-linux/**.

Se o repositório for **dedicado só ao site**, pode publicar `main` / root em
vez de criar `gh-pages`; o conteúdo e a URL continuam os mesmos.

## Caminho B — GitHub Actions (opcional, para quem usa git)

O workflow `.github/workflows/pages.yml` gera `site/` e publica com
`actions/deploy-pages` (sem chave privada obrigatória).

1. **Settings → Pages → Source:** `GitHub Actions`.
2. **Settings → Secrets and variables → Actions → Variables → New repository
   variable:** nome **`C41X0_PAGES_ACTIONS`**, valor **`true`**. Sem essa
   variável o workflow fica desligado (para não atrapalhar quem publica pela
   branch `gh-pages`); você também pode simplesmente desabilitar o workflow
   na aba **Actions**.
3. (Opcional, para assinar) **Settings → Secrets and variables → Actions →
   New repository secret**:
   - Nome: **`C41X0_GPG_PRIVATE_KEY`**
   - Valor: a chave **privada** em ASCII armor
     (`gpg --armor --export-secret-keys 78131F135358B9CF51C98B7957B3CD6C01A9897E`).
   - **Nunca** faça commit dessa chave.
4. Faça push em `main` ou crie uma tag `v*`. O workflow roda e publica.

Se `C41X0_GPG_PRIVATE_KEY` não existir, o workflow publica **sem assinatura**
e avisa no log. Nesse caso o `Signed-By` do APT vai recusar o repositório;
veja “Assinatura” abaixo.

> Escolha **uma** origem no Pages: branch `gh-pages` **ou** GitHub Actions.
> Se ficar em “Deploy from a branch”, o workflow de Actions não é necessário.

## Publicar os 2 pacotes grandes na Release `v1.0.0`

Faça isso **depois** de subir o site (ou antes; a URL não muda).

> **A Release precisa existir.** Enquanto `v1.0.0` não for publicada com os
> dois assets, os links de `pesados.html`/`pesados.json` retornam **404**.
> O `index.html` continua funcionando; só os dois downloads grandes ficam
> pendentes.

1. Abra **https://github.com/lipecc/c41x0-linux/releases**.
2. Clique em **Draft a new release**.
3. Em **Choose a tag**, digite **`v1.0.0`** e clique em
   **Create new tag: v1.0.0 on publish**.
4. **Target:** `main`.
5. **Release title:** `C41X0 Linux 1.0.0`.
6. Em **Attach binaries**, anexe os dois arquivos de `out/debs/`:
   - `aurora-player_1.1.1_amd64.deb`
   - `c41x0-branding_1.0.0_all.deb`
7. **Publish release**.
8. Confira se as URLs ficaram exatamente assim:
   - `https://github.com/lipecc/c41x0-linux/releases/download/v1.0.0/aurora-player_1.1.1_amd64.deb`
   - `https://github.com/lipecc/c41x0-linux/releases/download/v1.0.0/c41x0-branding_1.0.0_all.deb`

Se você usar outra tag, rode o build do site apontando para ela:

```sh
./scripts/site-build.sh --releases v1.0.0
```

O `pesados.json` é gerado com a tag, a URL, o tamanho e o SHA256 reais.

### Instalar os pacotes grandes (manual)

```sh
cd ~/Downloads
sha256sum aurora-player_1.1.1_amd64.deb c41x0-branding_1.0.0_all.deb
sudo apt install ./c41x0-branding_1.0.0_all.deb
sudo apt install ./aurora-player_1.1.1_amd64.deb
sudo apt install -f   # se faltar alguma dependência
```

Vários pacotes (`c41x0-desktop`, `c41x0-welcome` e
`c41x0-calamares-config`) dependem de `c41x0-branding`; instale o
`c41x0-branding` manualmente **antes** de pedir esses pacotes pelo APT.

## Assinatura

O site gerado inclui `dists/*/InRelease` e `dists/*/Release.gpg` assinados
com a chave `C41X0 Archive <repo@c41x0.example>`
(fingerprint `78131F135358B9CF51C98B7957B3CD6C01A9897E`). A chave pública
está em `c41x0-archive-keyring.gpg` / `.asc`.

- Não edite `dists/` depois de assinar: qualquer mudança invalida a
  assinatura.
- Se você regerar o site **sem** a chave privada, os arquivos de assinatura
  não existirão. O `index.html` mostra “Sem assinatura” e o APT com
  `Signed-By` falha. Nesse caso, importe a chave privada (nunca no git) e
  rode de novo.
- Para testar sem assinatura, use `Trusted: yes` **somente** em ambiente
  controlado. Em produção, assine.

## Fontes prontas para os usuários

Deb822 (`/etc/apt/sources.list.d/c41x0.sources`):

```text
Types: deb
URIs: https://lipecc.github.io/c41x0-linux
Suites: c41x0-stable
Components: main
Architectures: amd64
Signed-By: /usr/share/keyrings/c41x0-archive-keyring.gpg
Enabled: yes
```

Uma linha (`/etc/apt/sources.list.d/c41x0.list`):

```text
deb [signed-by=/usr/share/keyrings/c41x0-archive-keyring.gpg] https://lipecc.github.io/c41x0-linux c41x0-stable main
```

Canal **edge** (opcional, pin 100):

```text
Types: deb
URIs: https://lipecc.github.io/c41x0-linux
Suites: c41x0-edge
Components: main
Architectures: amd64
Signed-By: /usr/share/keyrings/c41x0-archive-keyring.gpg
Enabled: yes
```

Depois:

```sh
sudo apt update
sudo apt install c41x0-common c41x0-shell
```

## Recomendação sobre o `c41x0-branding` (fora do escopo deste site)

O pacote tem ~58 MiB porque:

- os papéis de parede `default.png`, `crepusculo.png` e `noite.png` têm
  ~10 MB cada (4032×2268);
- o `debian/rules` instala os mesmos papéis em **dois** caminhos
  (`/usr/share/c41x0/branding/wallpapers` e `/usr/share/backgrounds/c41x0`).

Sugestões para uma próxima versão (não feitas aqui):

1. Reprocessar os PNGs para JPEG/WebP de alta qualidade ou redimensionar
   para a resolução real do C41X0 (1280×800) — deve cair para poucos MB.
2. Instalar os papéis uma vez só e criar links simbólicos (ou hardlinks)
   para o segundo caminho.
3. Separar um pacote `c41x0-wallpapers` (opcional) do `c41x0-branding`
   (logo, tema, metadados). Assim o branding fica pequeno e volta ao APT.

Enquanto isso não acontece, o branding continua como download manual na
Release.

## Checklist rápido

- [ ] Branch `gh-pages` criada (ou repositório dedicado com `main`).
- [ ] Conteúdo de `site/` na **raiz** da branch.
- [ ] `.nojekyll` criado por “Add file → Create new file”.
- [ ] Pages em `Deploy from a branch` → `gh-pages` → `/ (root)`.
- [ ] Release `v1.0.0` com os 2 `.deb` grandes.
- [ ] `https://lipecc.github.io/c41x0-linux/` abre o `index.html`.
- [ ] `sudo apt update` funciona com a linha `Signed-By`.
