# Conecta+

Catálogo web de profissionais autônomos e pequenos estabelecimentos de serviços da sua região. Projeto realizado para a matéria Integração Contínua da UTFPR - DV.

## 1. Sobre o projeto

O **Conecta+** é uma SPA (Single Page Application) que facilita a busca por profissionais autônomos e pequenos estabelecimentos que oferecem serviços em determinada região. A aplicação permite que os usuários encontrem profissionais de diferentes áreas, consultem informações sobre os serviços oferecidos, visualizem avaliações e encontrem formas de contato.

O objetivo é aproximar clientes e prestadores de serviços, facilitando a divulgação de pequenos negócios e a contratação de profissionais locais.

> Esta é a primeira versão do projeto. Os profissionais, telefones e avaliações exibidos são **fictícios** e servem apenas para demonstração.

O projeto também é o objeto de estudo da disciplina: além da aplicação, o repositório contém um pipeline completo de integração e entrega contínuas, com testes, análise de qualidade, segurança, build, deploy, monitoramento e container Docker.
 
```text
Código → Testes → Qualidade → Segurança → Build → Deploy → Aplicação → Monitoramento
```

### Como executar o projeto localmente

Não há dependências para instalar. Como a aplicação carrega o arquivo JSON via `fetch` e usa ES Modules, é necessário servi-la por um servidor HTTP local (abrir o `index.html` direto pelo navegador não funciona).

1. Clone o repositório e entre na pasta:

   ```bash
   git clone https://github.com/CamiBregalda/conecta-plus.git
   cd conecta-plus
   ```

2. Inicie um servidor local (use uma das opções):

   ```bash
   # Python 3
   python3 -m http.server 3000

   # ou, com Node.js
   npx serve .
   ```

3. Acesse <http://localhost:3000> no navegador.

Também é possível usar a extensão **Live Server** do VS Code.

Para executar localmente as mesmas verificações do pipeline (requer Node.js 20 ou superior):

```bash
npm ci          # instala as dependências (o projeto não possui dependências de terceiros)
npm run lint    # verifica sintaxe e boas práticas do JavaScript
npm test        # executa os testes automatizados (inclui os do health check)
npm run coverage # testes com cobertura (gera coverage/lcov.info)
npm run build   # valida o projeto e gera a pasta dist/
```

### Aplicação publicada
 
Não é necessário rodar o projeto localmente para usá-lo: a aplicação está **implantada e acessível publicamente** no GitHub Pages.
 
**https://camibregalda.github.io/conecta-plus/**
 
A publicação é automática e feita pelo **GitHub Actions**. A cada push na branch `main`, o pipeline (`.github/workflows/ci.yml`) executa testes, qualidade e segurança e, se o gate aprovar, o job **Deploy (GitHub Pages)** publica o artefato gerado pelo build. Nenhum passo manual é necessário. Detalhes nas seções [7. Pipeline CI/CD](#7-pipeline-cicd) e [12. Deploy](#12-deploy).

## 2. Serviço proposto

### Problema que o serviço pretende resolver

Hoje, encontrar um bom eletricista, diarista ou técnico costuma depender de indicações informais ou de buscas dispersas na internet, sem comparação de preços ou avaliações confiáveis. Do outro lado, muitos profissionais autônomos e pequenos negócios locais têm pouca visibilidade e poucos canais acessíveis de divulgação.

O Conecta+ reúne essas informações em um só lugar: o cliente encontra, compara e entra em contato com profissionais da região; o profissional ganha vitrine para o seu trabalho.

### Possibilidades de monetização

1. **Anúncios patrocinados:** profissionais pagam para aparecer em posições de destaque (já representados pelo selo "Patrocinado" e pela prioridade na ordenação por relevância).
2. **Publicidade:** espaços destinados a anúncios de estabelecimentos e empresas locais (já reservados na lateral e entre os resultados do catálogo).

### Público-alvo

- Usuários que precisam encontrar assistência técnica.
- Profissionais autônomos que desejam divulgar seus serviços.
- Pequenos estabelecimentos que buscam ampliar sua visibilidade.

## 3. Funcionalidades

| Funcionalidade | Descrição |
| --- | --- |
| Catálogo de serviços | Exibe os profissionais cadastrados na plataforma. |
| Pesquisa | Busca profissionais pelo nome ou serviço (ignora acentos e maiúsculas). |
| Filtros | Filtra por categoria, localização, faixa de preço e disponibilidade; permite ordenar os resultados. Os filtros ficam na URL e podem ser compartilhados. |
| Perfil profissional | Mostra descrição, serviços com valores de referência e contato (WhatsApp, telefone e e-mail). |
| Avaliações | Exibe notas, distribuição e comentários de clientes. É possível enviar uma nova avaliação (salva no `localStorage` do navegador). |
| Destaques | Exibe profissionais patrocinados na página inicial e nas primeiras posições da busca. |
| Publicidade | Espaços reservados para anúncios de estabelecimentos locais. |

Navegação (rotas por hash):

- `#/` – página inicial
- `#/profissionais` – catálogo com busca e filtros
- `#/profissional/:id` – perfil do profissional
- `#/sobre` – sobre o projeto

## 4. Tecnologias utilizadas

| Área | Tecnologia | Uso |
| --- | --- | --- |
| Aplicação | HTML5, CSS3 e JavaScript (ES Modules), sem frameworks | SPA com roteamento próprio por hash (`hashchange`) |
| Dados | Arquivo JSON (`data/profissionais.json`) e `localStorage` | Dados fictícios e avaliações do usuário |
| Scripts | Node.js 22 e npm (sem dependências de terceiros) | Lint, testes, cobertura, build e health check |
| Testes | `node:test` (runner nativo do Node.js) | Testes unitários e do health check |
| Qualidade | SonarQube Cloud | Análise de qualidade e Quality Gate |
| Segurança | Semgrep, `npm audit`, Gitleaks, Dependabot | SAST, SCA, secret scanning e atualização de dependências |
| CI/CD | GitHub Actions | Pipeline, deploy e monitoramento |
| Hospedagem | GitHub Pages | Publicação da aplicação |
| Container | Docker, nginx e GitHub Container Registry | Imagem da aplicação (opcional) |
| Versionamento | Git e GitHub | Código, pull requests e Issues |
 
**Por que sem frameworks e sem dependências?** O projeto é um catálogo estático, então HTML, CSS e JavaScript puros são suficientes. Isso deixa o build simples e reprodutível, reduz a superfície de ataque da cadeia de suprimentos (não há pacotes de terceiros para auditar) e permite que o pipeline foque nas etapas estudadas na disciplina.

## 5. Arquitetura da aplicação
 
A aplicação roda inteiramente no navegador. Não há backend: os dados são lidos de um arquivo JSON estático e as avaliações enviadas pelo usuário ficam no `localStorage`.
 
```text
Navegador
 └─ index.html ──► js/main.js            (inicialização, rotas e menu)
      ├─ router.js                       lê o hash da URL (#/rota?filtros) e escolhe a view
      ├─ views/                          home · catalogo · perfil · sobre · naoEncontrada
      │    ├─ componentes.js             cards, estrelas, avatar, anúncio
      │    ├─ filtros.js                 busca, filtros e ordenação (lógica pura)
      │    └─ utils.js                   formatação, escape de HTML e links de contato
      └─ dados.js                        única camada de acesso a dados
           ├─ fetch  data/profissionais.json     (somente leitura)
           └─ localStorage  conectaplus:avaliacoes (avaliações do usuário)
```
 
**Decisões de arquitetura**
 
- **Roteamento por hash** (`#/rota`): funciona em qualquer hospedagem estática, como o GitHub Pages, sem configuração de servidor, e a aplicação roda no subcaminho `/conecta-plus/` porque todos os caminhos de arquivos são relativos.
- **Lógica separada da interface:** `filtros.js` e `utils.js` são funções puras, sem acesso ao DOM, o que permite testá-las de forma automatizada.
- **Camada de dados isolada:** apenas `dados.js` sabe de onde os dados vêm. A evolução para um backend ou uma API pública pode ser feita trocando esse módulo.
- **HTML escapado:** todo texto vindo dos dados ou digitado pelo usuário e inserido nos templates passa por `esc()`, que evita injeção de HTML (XSS).
**Estrutura do projeto**
 
```text
conecta-plus/
├── .github/
│   ├── workflows/ci.yml            # Pipeline de CI/CD (GitHub Actions)
│   ├── workflows/monitoramento.yml # Monitoramento da aplicação publicada
│   └── dependabot.yml              # Atualização automática de dependências
├── css/styles.css                  # Estilos e responsividade
├── data/profissionais.json         # Dados fictícios (mock)
├── docker/nginx.conf               # Configuração do nginx do container
├── js/
│   ├── main.js · router.js · dados.js · filtros.js · componentes.js · utils.js
│   └── views/                      # Uma "página" por arquivo
├── scripts/
│   ├── build.mjs                   # Build: valida o projeto e gera dist/
│   ├── lint.mjs                    # Lint sem dependências
│   ├── coverage.mjs                # Testes com cobertura (lcov)
│   └── healthcheck.mjs             # Health check da aplicação publicada
├── tests/                          # Testes automatizados
├── .dockerignore · Dockerfile      # Imagem da aplicação
├── .gitignore · .gitleaks.toml · .semgrepignore
├── index.html                      # Casca da SPA
├── package.json · package-lock.json
└── sonar-project.properties        # Configuração do SonarQube
```

## 6. Estratégia de branches e versionamento
 
**Branches**
 
| Branch | Função |
| --- | --- |
| `main` | Única branch de longa duração. Representa a versão publicada: todo push nela executa o pipeline completo, inclusive deploy e publicação da imagem Docker. |
| `feature/<descrição>`, `fix/<descrição>`, `docs/<descrição>` | Branches curtas criadas a partir da `main` para cada alteração e integradas por **pull request**. |
| `dependabot/*` | Criadas automaticamente pelo Dependabot para propor atualizações de dependências e de actions. |
 
**Fluxo de trabalho**
 
```text
branch curta ──► pull request ──► pipeline (sem deploy) ──► gate aprovado ──► merge na main ──► pipeline completo + deploy
```
 
1. A alteração é feita numa branch curta e enviada ao GitHub.
2. O pull request para a `main` dispara o pipeline: testes, qualidade, segurança e build, **sem deploy**.
3. Com o **Gate** aprovado, o pull request é integrado.
4. O push na `main` executa o pipeline de novo e, passando, faz o deploy.
 
**Commits:** mensagens curtas, no imperativo e com uma mudança lógica por commit (por exemplo, `Add docker`, `Add tests`).
 
**Versionamento**
 
- **Versão do projeto:** [SemVer](https://semver.org/lang/pt-BR/) (`MAJOR.MINOR.PATCH`), registrada no campo `version` do `package.json` (atualmente `1.0.0`). Versões marcadas são identificadas por tags Git no formato `vX.Y.Z`.
- **Versão da imagem Docker:** cada publicação gera as tags `latest` e `sha-<hash-completo-do-commit>`, permitindo identificar exatamente o commit de origem.
- **Dependências:** o `package-lock.json` fixa as versões, e o Dependabot propõe atualizações por pull request.

## 7. Pipeline CI/CD
 
O pipeline é definido em `.github/workflows/ci.yml` e executa no **GitHub Actions**, em máquinas `ubuntu-latest`.
 
**Quando executa**
 
- **push** na branch `main`: todas as etapas, **incluindo o deploy**;
- **pull request** para a `main`: verificações e build, **sem deploy**.
```text
PUSH / PULL REQUEST
        │
        ├──► 1 TESTES ──► 2 QUALIDADE (SonarQube) ────┐
        │     (lint + unitários + cobertura)          │
        │                                             │
        ├──► 3 SAST     (Semgrep)    ─────────────────┤   (jobs independentes,
        ├──► 4 SCA      (npm audit)  ─────────────────┼──  executam em paralelo)
        └──► 5 SECRETS  (Gitleaks)   ─────────────────┘
                                                      │
                                                      ▼
                           6 GATE (reúne os resultados e bloqueia se algo falhou)
                                                      │
                                                      ├── falha ──► ✗  (nada é construído nem publicado)
                                                      ▼ sucesso
                                                           ├──► 7 BUILD    npm run build → artefato dist/
                                                           │         │
                                                           │         ▼
                                                           │    8 DEPLOY   GitHub Pages (somente em push na main)
                                                           │         │
                                                           │         ▼
                                                           │    APLICAÇÃO PUBLICADA ✓
                                                           │
                                                           └──► 9 DOCKER  imagem → teste → GHCR
```
 
| Job | Nome no GitHub Actions | O que faz |
| --- | --- | --- |
| `testes` | 1. Testes (lint, unitários, cobertura) | `npm ci`, `npm run lint`, `npm test` e `npm run coverage`. Guarda o relatório de cobertura como artefato. |
| `qualidade` | 2. Qualidade (SonarQube) | Depende de `testes`. Baixa a cobertura e executa o SonarQube com `-Dsonar.qualitygate.wait=true`. |
| `sast` | 3. SAST (Semgrep) | Análise estática do código-fonte. |
| `sca` | 4. SCA (npm audit) | Análise de dependências e vulnerabilidades conhecidas. |
| `secrets` | 5. Secrets (Gitleaks) | Procura credenciais no código e no histórico do Git. |
| `gate` | 6. Gate (bloquear falhas) | Espera `testes`, `qualidade`, `sast`, `sca` e `secrets`; reprova se qualquer um não terminou em `success`. |
| `build` | 7. Build e artefato | Depende de `gate`. Gera e publica o artefato `dist/`. |
| `deploy` | 8. Deploy (GitHub Pages) | Depende de `build`. Publica o artefato (apenas em push na `main`). |
| `docker` | 9. Docker (imagem) | Depende de `gate`. Constrói, testa e publica a imagem. |
 
Testes e qualidade rodam em sequência; as verificações de segurança são jobs independentes e rodam ao mesmo tempo, para o pipeline terminar mais rápido. O `gate` junta todos os resultados e só então o `build` começa. Se qualquer etapa falhar, o pipeline é marcado como reprovado (✗) e as etapas seguintes não são executadas.
 
**Segredos e variáveis usados pelo pipeline**
 
| Nome | Tipo | Uso |
| --- | --- | --- |
| `SONAR_TOKEN` | Secret do repositório | Autenticação no SonarQube Cloud |
| `GITHUB_TOKEN` | Automático, gerado pelo GitHub | Gitleaks, publicação da imagem no GHCR e Issues do monitoramento |
| `APP_URL` | Variável do repositório (opcional) | URL monitorada; se ausente, usa a URL padrão do GitHub Pages |
 
**Permissões:** por padrão, o workflow só lê o repositório (`contents: read`). As permissões extras são concedidas apenas ao job que precisa delas: `pages: write` e `id-token: write` ao deploy, `packages: write` ao Docker.
 
**Como verificar uma execução**
 
1. Acesse o repositório no GitHub e abra a aba **Actions**.
2. Selecione a execução desejada (cada commit ou pull request gera uma).
3. Um ícone verde (✓) indica sucesso; um ícone vermelho (✗) indica falha. O gráfico da execução mostra a sequência de jobs.
4. Clique no job desejado para ver o log de cada passo. Em caso de falha, o passo com erro fica destacado e o log mostra o motivo.
```text
Commit → Pipeline → Build ✓ → Deploy
Commit → Pipeline → Falha ✗ (bloqueado no gate, sem deploy)
```
## 8. Testes automatizados
 
Os testes usam o runner nativo do Node.js (`node:test`), sem bibliotecas externas, e ficam em `tests/`:
 
| Arquivo | Testes | O que cobre |
| --- | --- | --- |
| `filtros.test.mjs` | 6 | Busca (sem acentos e por serviço), filtros de categoria, cidade, preço e disponibilidade, ordenação e ida e volta dos filtros pela URL |
| `utils.test.mjs` | 8 | Escape de HTML, normalização de texto, formatação de preço e data, iniciais, links de WhatsApp e telefone |
| `healthcheck.test.mjs` | 9 | Health check contra um servidor local simulado: aplicação saudável, HTTP 500, conteúdo ausente, dados inválidos, servidor fora do ar, novas tentativas e códigos de saída do script |
 
**Total: 23 testes.**
 
```bash
npm test            # executa todos os testes
npm run coverage    # executa com cobertura e gera coverage/lcov.info
```
 
**Cobertura** (medida pelo `npm run coverage`, nos módulos de lógica testados):
 
| Módulo | Linhas | Ramos | Funções |
| --- | --- | --- | --- |
| `js/filtros.js` | 100% | 75% | 89,5% |
| `js/utils.js` | 100% | 96,4% | 100% |
| `scripts/healthcheck.mjs` | 98,5% | 81,4% | 100% |
| **Total** | **99,3%** | **82,9%** | **95,9%** |
 
**Limitação conhecida:** o código de interface, que manipula o DOM (`js/views/`, `router.js`, `componentes.js`), não possui testes unitários. A lógica que pode ser isolada da interface (filtros e utilitários) foi separada justamente para ser testável.
 
**No pipeline:** o job `testes` executa lint, testes e cobertura. Qualquer teste que falhe reprova o job e, por consequência, o gate.
 
## 9. Qualidade de código
 
A qualidade é verificada em duas camadas.
 
**1. Lint (`npm run lint` → `scripts/lint.mjs`).** Verificação sem dependências, executada no job `testes`, sobre `js/`, `scripts/` e `tests/`:
 
| Regra | O que impede |
| --- | --- |
| Sintaxe | Arquivo JavaScript inválido |
| `no-var` | Uso de `var` (usar `const`/`let`) |
| `eqeqeq` | Uso de `==` e `!=` (usar `===` e `!==`) |
| `no-eval` | `eval()` e `new Function()` |
| `no-debugger` | `debugger` esquecido no código |
| `no-console-log` | `console.log` no código do navegador (`js/`) |
 
Qualquer violação encerra o script com código 1 e reprova o pipeline.
 
**2. Análise de qualidade com o SonarQube Cloud.** O job `qualidade` executa o scanner com `-Dsonar.qualitygate.wait=true`: o pipeline **espera** o resultado do Quality Gate e é reprovado se ele não for atendido. A configuração fica em `sonar-project.properties`:
 
- `sonar.organization` e `sonar.projectKey`: identificam o projeto no SonarQube Cloud;
- `sonar.javascript.lcov.reportPaths=coverage/lcov.info`: relatório de cobertura gerado por `npm run coverage` e passado entre os jobs como artefato;
- `sonar.exclusions=dist/**,coverage/**`: arquivos gerados que não devem ser analisados.
O `SONAR_TOKEN` é guardado como secret do repositório. No painel do SonarQube Cloud, a **Análise Automática** precisa estar desativada (*Administration → Analysis Method*), porque ela conflita com a análise executada pelo pipeline.
 
O painel do projeto mostra bugs, vulnerabilidades, *code smells*, duplicação, cobertura e o status do Quality Gate: <https://sonarcloud.io/summary/new_code?id=CamiBregalda_conecta-plus>.

## 10. Segurança
 
O pipeline incorpora verificações de segurança que rodam em paralelo com os testes e a análise de qualidade, **antes do build**, e são consolidadas pelo gate. Se qualquer verificação falhar, o gate reprova a execução e o build e o deploy não acontecem.
 
```text
          ┌─► SAST     (Semgrep)    ─┐
Código ───┼─► SCA      (npm audit)  ─┼─► GATE ─► sucesso ✓ → Build → Deploy
          └─► Secrets  (Gitleaks)   ─┘     └──► falha  ✗ (bloqueia)
```
 
| Etapa | Ferramenta | O que verifica | Quando reprova |
| --- | --- | --- | --- |
| SAST | [Semgrep](https://semgrep.dev) | Analisa o código-fonte em busca de padrões inseguros (como `innerHTML` com dados não tratados, `eval` e XSS), com as regras `p/javascript`, `p/owasp-top-ten` e `p/cwe-top-25`. | Qualquer achado (`--error`) |
| SCA | `npm audit` | Compara as dependências do `package-lock.json` com a base de vulnerabilidades conhecidas (CVEs / GitHub Advisory Database). | Vulnerabilidade de severidade **alta** ou **crítica** |
| Secrets | [Gitleaks](https://github.com/gitleaks/gitleaks) | Procura chaves de API, tokens e chaves privadas no código **e em todo o histórico do Git** (`fetch-depth: 0`). | Qualquer segredo encontrado |
| Gate | Job `gate` | Reúne o resultado dos testes, da qualidade e das verificações de segurança. | Qualquer etapa diferente de `success` |
 
### Por que essas ferramentas
 
- **Semgrep (SAST):** é gratuito, roda sem conta ou token e entende JavaScript. Suas regras são legíveis e cobrem OWASP Top 10 e CWE Top 25, e a execução é rápida o suficiente para rodar a cada push. O relatório completo fica disponível como artefato (`semgrep-report`).
- **npm audit (SCA):** já vem com o npm, então não adiciona nenhuma dependência nova à cadeia de suprimentos. Lê diretamente o `package-lock.json`, que o `npm ci` garante ser o que de fato é instalado.
- **Gitleaks (secret scanning):** examina também o histórico, o que importa porque um segredo removido num commit posterior continua exposto nos commits antigos. Usa regras padrão mantidas pela comunidade e é configurável em `.gitleaks.toml`.
- **Gate:** transforma os resultados em uma única decisão e impede que um merge com falha seja integrado.
### Segredos e credenciais
 
- **Nenhuma credencial está no código-fonte.** A aplicação é estática, não usa chaves de API, e os dados do repositório são fictícios.
- Valores sensíveis do pipeline, como o `SONAR_TOKEN`, ficam em **GitHub Secrets** (*Settings → Secrets and variables → Actions*) e são lidos no workflow como `${{ secrets.SONAR_TOKEN }}`. O GitHub mascara esses valores nos logs. Para as pull requests do Dependabot, o token também precisa existir na área **Dependabot** de secrets, que é separada.
- O `.gitignore` bloqueia o versionamento de `.env` e `.env.*`.
- Se um segredo for exposto, ele deve ser **revogado e substituído imediatamente**; apagá-lo do código não basta, pois ele permanece no histórico.

### Segurança da cadeia de suprimentos
 
- **`npm ci`** instala exatamente as versões do `package-lock.json`, de forma reproduzível.
- **Dependabot** (`.github/dependabot.yml`) abre pull requests semanais para atualizar dependências npm, as actions do pipeline e as imagens base do `Dockerfile`, com `cooldown` de 7 dias: versões recém-publicadas só são propostas depois de uma semana, o que reduz o risco de pacotes maliciosos ou instáveis.
- **Menor privilégio:** o `GITHUB_TOKEN` só lê o repositório por padrão, e permissões adicionais são concedidas por job.
- **Poucas dependências:** o projeto não usa bibliotecas de terceiros, o que reduz a superfície de ataque.

### Decisão de segurança registrada
 
O Semgrep possui uma regra que recomenda referenciar as actions do GitHub por **SHA de commit** em vez de por tag (como `@v7`), porque uma tag pode ser redirecionada pelo dono da action. Essa regra está **desativada** no pipeline (`--exclude-rule ...github-actions-mutable-action-tag`).
 
- **Motivo:** as actions usadas são de organizações oficiais e conhecidas (`actions/*`, `docker/*`, `SonarSource` e `gitleaks`) e o Dependabot propõe as atualizações por pull request, com revisão, como mostram as PRs que ele abriu para o projeto.
- **Risco aceito:** uma tag comprometida pelo dono da action poderia afetar o pipeline até ser detectada.
- **Evolução possível:** fixar cada action por SHA (o Dependabot continua atualizando os SHAs) e reativar a regra.

## 11. Build e artefatos
 
```text
Código-fonte → Validações → Testes → Build → Artefato → Deploy
```
 
**Como o build é realizado.** O job `build` só começa depois que o gate aprova testes, qualidade e segurança. Ele executa `npm ci` e `npm run build`, que roda `scripts/build.mjs`. Como a SPA é feita em HTML, CSS e JavaScript puros, não há transpilação nem empacotamento: o build **valida e copia**. Ele verifica:
 
1. o arquivo `data/profissionais.json` (JSON válido, campos obrigatórios e ids únicos);
2. a sintaxe de todos os arquivos JavaScript;
3. se todos os `import` apontam para arquivos existentes;
4. se os arquivos referenciados pelo `index.html` existem.
Se tudo estiver correto, copia os arquivos da aplicação para a pasta `dist/`. Qualquer erro encerra o script com código 1 e reprova o pipeline.
 
**Quais arquivos constituem o artefato.** O conteúdo de `dist/`, apenas o que o navegador precisa para executar a aplicação:
 
| Arquivo | Função |
| --- | --- |
| `index.html` | Página única da SPA |
| `css/styles.css` | Estilos |
| `js/` (`main.js`, `router.js`, `dados.js`, `filtros.js`, `componentes.js`, `utils.js` e `views/`) | Módulos JavaScript |
| `data/profissionais.json` | Dados fictícios carregados via `fetch` |
 
Ficam **fora** do artefato: testes, scripts, `package.json`, `.github/`, `README.md` e as configurações de segurança e de qualidade.
 
**Em qual etapa ele é produzido.** No job `build`, depois do gate. O passo `actions/upload-pages-artifact` empacota `dist/` num artefato chamado `github-pages`, que pode ser baixado na aba **Actions**, na própria execução.
 
**Como é usado na publicação.** O job `deploy` não reconstrói nada: ele recebe o artefato exatamente como o `build` o gerou e o publica. Assim, o que foi testado, verificado e construído é o que vai ao ar. A imagem Docker executa o mesmo `npm run build` no seu primeiro estágio.
 
Para gerar o artefato localmente: `npm run build`.
 
## 12. Deploy
 
- **Hospedagem:** [GitHub Pages](https://pages.github.com), integrado ao próprio repositório e gratuito para repositórios públicos. Serve arquivos estáticos, que é exatamente o que a SPA precisa.
- **Publicação automatizada:** o job `deploy` do `ci.yml` roda a cada push na `main`, depois do build e do gate, usando o ambiente `github-pages` (`actions/deploy-pages`). Ele não é executado em pull requests.
- **Segurança do deploy:** o job recebe só as permissões `pages: write` e `id-token: write`, e nenhuma senha ou chave é guardada. A autenticação é feita por OIDC.
- **Rotas:** a navegação usa hash e os caminhos de arquivos são relativos, por isso a aplicação funciona normalmente no subcaminho `/conecta-plus/` do GitHub Pages.
- **Endereço da aplicação:** https://camibregalda.github.io/conecta-plus/
**Configuração inicial (uma única vez).** Em **Settings → Pages → Build and deployment**, selecione **Source: GitHub Actions**. Depois disso, o próximo push na `main` publica a aplicação.
 
**Voltar a uma versão anterior (rollback).** Reverta o commit com problema na `main` (`git revert`). O push dispara o pipeline, que publica novamente a versão anterior. Também é possível reexecutar o workflow de um commit anterior pela aba **Actions**.

## 13. Monitoramento e observabilidade

Depois do deploy, um workflow separado verifica automaticamente se a aplicação publicada continua disponível e funcional, sem serviços externos pagos, usando apenas o GitHub Actions.

```text
GitHub Actions → Aplicação publicada → Health Check → Sucesso ✓ / Falha ✗
```

### CI/CD × Monitoramento

| | CI/CD (`ci.yml`) | Monitoramento (`monitoramento.yml`) |
| --- | --- | --- |
| **Pergunta que responde** | Esta nova versão pode ser validada e entregue? | A versão **já publicada** continua no ar? |
| **Quando roda** | A cada push ou pull request para a `main` | A cada 30 minutos, após cada deploy e sob demanda |
| **O que verifica** | Código: testes, qualidade, segurança e build | A URL pública da aplicação |
| **Se falhar** | Bloqueia o merge e o deploy | Abre uma Issue de indisponibilidade |

### Quando o monitoramento é executado

O workflow `.github/workflows/monitoramento.yml` possui três gatilhos:

- **Periodicamente (`schedule`):** a cada 30 minutos (`*/30 * * * *`, horário UTC; o GitHub pode atrasar a execução em alguns minutos).
- **Após o deploy (`workflow_run`):** quando o workflow `CI` termina com sucesso na `main`, ou seja, logo depois de uma nova versão ser publicada.
- **Manualmente (`workflow_dispatch`):** pela aba **Actions → Monitoramento → Run workflow**, com a opção de informar outra URL.

### Como a disponibilidade é identificada

O script `scripts/healthcheck.mjs` (Node.js, sem dependências) acessa a URL pública e executa quatro verificações:

| Verificação | A aplicação é considerada indisponível quando… |
| --- | --- |
| Página inicial | não responde HTTP 200, demora mais de 15 s ou falha o acesso (DNS, conexão recusada etc.) |
| Conteúdo esperado | responde 200, mas a página não contém o texto `Conecta+` (por exemplo, uma página de erro ou de manutenção) |
| Dados (`data/profissionais.json`) | não responde 200 ou não é uma lista JSON válida e não vazia |
| Arquivos principais (`css/styles.css` e `js/main.js`) | não respondem HTTP 200 |

- **Disponível ✅:** todas as verificações passam. O job termina com sucesso (✓).
- **Indisponível ❌:** alguma verificação falha em todas as tentativas. O script sai com código 1 e o job termina com falha (✗).
- **Novas tentativas:** são feitas até 3 tentativas, com intervalo de 15 s (30 s após um deploy, para dar tempo de o GitHub Pages propagar). Assim, uma oscilação momentânea não gera alarme falso.
- **URL monitorada:** a variável do repositório `APP_URL`, se existir; caso contrário, a URL padrão do GitHub Pages (`https://<usuário>.github.io/<repositório>/`).

### Como o resultado é registrado e comunicado

- **Histórico do GitHub Actions:** cada execução aparece na aba **Actions** com ✓ ou ✗, e o **resumo da execução** traz uma tabela com o resultado e o tempo de cada verificação.
- **Issue automática:** quando a aplicação fica indisponível, o workflow abre uma Issue com o rótulo `indisponibilidade`, contendo a URL, o horário e o link da execução. Se a Issue já estiver aberta, apenas comenta. Quando a aplicação volta, a Issue é **fechada automaticamente** com um comentário de recuperação.
- **Notificações:** a abertura da Issue e a falha do workflow geram as notificações padrão do GitHub (e-mail e central de notificações) para quem acompanha o repositório.
- **Outros sinais disponíveis:** logs de cada job, artefatos de cobertura e do Semgrep, painel de qualidade no SonarQube, e o endpoint `/healthz` e o `HEALTHCHECK` do container Docker.

### Como demonstrar uma execução

1. Abra **Actions → Monitoramento → Run workflow** (ou aguarde a execução agendada).
2. Abra a execução e o job **Health check da aplicação**: o log mostra cada verificação com ✔ ou ✖, e o resumo traz a tabela.
3. Para demonstrar uma falha, execute manualmente informando uma URL inexistente (por exemplo, `https://camibregalda.github.io/url-que-nao-existe/`). A execução termina com ✗ e uma Issue de indisponibilidade é aberta. Ao executar novamente com a URL correta, a Issue é fechada.
O mesmo script pode ser executado localmente:
 
```bash
node scripts/healthcheck.mjs https://camibregalda.github.io/conecta-plus/
```
 
> **Observação:** o GitHub desativa workflows agendados em repositórios públicos sem atividade por 60 dias. Se isso acontecer, basta reativar o workflow na aba **Actions**.

## 14. Docker (bônus)

A aplicação também pode ser executada em container. A imagem é construída, testada e publicada automaticamente pelo pipeline, sem custo e sem cadastro de cartão: o registry é o **GitHub Container Registry (GHCR)**, gratuito e integrado ao repositório.
 
| Arquivo | Função |
| --- | --- |
| `Dockerfile` | Receita da imagem, em dois estágios |
| `docker/nginx.conf` | Configuração do nginx: porta 8080, compressão, cabeçalhos de segurança e `/healthz` |
| `.dockerignore` | Arquivos que ficam fora do build (`.git`, `node_modules`, testes, `.env` etc.) |
 
**Como a imagem é construída.** O `Dockerfile` usa **multi-stage build**:
 
1. **Estágio `build`** (`node:22-alpine`): instala as dependências com `npm ci` e executa `npm run build`, o mesmo build do pipeline, gerando `dist/`.
2. **Estágio final** (`nginxinc/nginx-unprivileged:1.27-alpine`): copia **apenas** o `dist/` e a configuração do nginx.
A imagem final não contém Node.js, código-fonte, testes nem dependências de desenvolvimento, o que a deixa pequena e reduz a superfície de ataque. O nginx roda como **usuário não-root** (porta 8080) e há um `HEALTHCHECK` que consulta `/healthz`, de modo que o Docker sinaliza o container como `unhealthy` se a aplicação parar de responder.

### Executar localmente

```bash
# construir a imagem
docker build -t conecta-plus .
 
# executar o container
docker run --rm -p 8080:8080 conecta-plus
```
 
Acesse <http://localhost:8080>. Para usar a imagem já publicada, sem construir:
 
```bash
docker run --rm -p 8080:8080 ghcr.io/camibregalda/conecta-plus:latest
```

### Integração ao pipeline

O job `docker` do `ci.yml` roda depois do gate (ou seja, só se testes, qualidade e segurança passaram) e executa:

1. **Construir a imagem** com o Docker Buildx, usando cache do GitHub Actions para acelerar.
2. **Executar o container** e esperar o endpoint `/healthz` responder.
3. **Testar a aplicação dentro do container** com o mesmo `scripts/healthcheck.mjs` usado no monitoramento (página, conteúdo, dados e arquivos).
4. **Publicar no GHCR**, somente em push na `main`: a imagem recebe as tags `latest` e `sha-<hash-completo-do-commit>` (para saber exatamente de qual commit veio) e rótulos OCI com os metadados do repositório.

Em pull requests, o pipeline constrói e testa a imagem, mas **não publica**.

### Segurança

- A autenticação no GHCR usa o `GITHUB_TOKEN` automático, com a permissão `packages: write` concedida somente a esse job. Nenhuma senha ou token é guardado no repositório.
- A imagem roda sem privilégios de root, o `.dockerignore` impede que `.env` e chaves entrem no contexto de build, e o nginx envia cabeçalhos de segurança (CSP, `X-Content-Type-Options`, `X-Frame-Options`).
- O Dependabot também acompanha as imagens base do `Dockerfile`.

> **Observação:** no primeiro envio, confira em **Packages** (página do repositório ou do perfil) se a visibilidade da imagem está como **Public**; se estiver privada, altere em *Package settings → Change visibility*.

## 15. Evidências
 
Onde conferir cada etapa do projeto funcionando:
 
| Requisito | Onde ver | O que mostra |
| --- | --- | --- |
| Aplicação publicada | <https://camibregalda.github.io/conecta-plus/> | SPA no ar, acessível pela Internet |
| Pipeline CI/CD | [Actions → CI](https://github.com/CamiBregalda/conecta-plus/actions/workflows/ci.yml) | Execuções com todos os jobs: testes, qualidade, segurança, gate, build, deploy e Docker |
| Falha bloqueada pelo gate | [Actions → CI](https://github.com/CamiBregalda/conecta-plus/actions/workflows/ci.yml) | Execuções reprovadas (✗), nas quais build e deploy não foram executados |
| Qualidade de código | [SonarQube Cloud](https://sonarcloud.io/summary/new_code?id=CamiBregalda_conecta-plus) | Análise, cobertura e Quality Gate |
| Segurança (SAST, SCA, secrets) | Job **SAST**, **SCA** e **Secrets** de uma execução do CI | Logs do Semgrep, `npm audit` e Gitleaks; artefato `semgrep-report` |
| Cadeia de suprimentos | [Pull requests do Dependabot](https://github.com/CamiBregalda/conecta-plus/pulls?q=is%3Apr+author%3Aapp%2Fdependabot) | Atualizações propostas automaticamente |
| Artefato de build | Resumo de uma execução do CI, seção *Artifacts* | Artefato `github-pages` (conteúdo de `dist/`) |
| Monitoramento | [Actions → Monitoramento](https://github.com/CamiBregalda/conecta-plus/actions/workflows/monitoramento.yml) | Histórico das verificações periódicas |
| Alerta de indisponibilidade | [Issues com o rótulo `indisponibilidade`](https://github.com/CamiBregalda/conecta-plus/issues?q=label%3Aindisponibilidade) | Issue aberta na falha e fechada na recuperação |
| Docker | Pacotes do repositório no GitHub (GHCR) e o job **Docker (imagem)** | Imagem publicada e teste do container |
| Histórico de alterações | [Commits](https://github.com/CamiBregalda/conecta-plus/commits/main) | Evolução do projeto |

## 16. Estrutura do projeto

```text
conecta-plus/
├── .github/workflows/ci.yml  # Pipeline de CI e segurança (GitHub Actions)
├── .github/workflows/monitoramento.yml  # Monitoramento da aplicação publicada
├── .github/dependabot.yml    # Atualização automática de dependências e actions
├── .gitleaks.toml        # Configuração do secret scanning
├── .semgrepignore        # Pastas ignoradas pelo SAST
├── Dockerfile            # Imagem da aplicação (multi-stage: build + nginx)
├── docker/nginx.conf     # Configuração do nginx do container
├── .dockerignore         # Arquivos fora do contexto de build
├── scripts/lint.mjs      # Lint sem dependências
├── scripts/coverage.mjs  # Testes com cobertura (lcov)
├── scripts/build.mjs     # Build: valida o projeto e gera o artefato dist/
├── scripts/healthcheck.mjs   # Health check da aplicação publicada
├── tests/                # Testes automatizados
├── package.json          # Scripts npm (build e test)
├── index.html            # Casca da SPA (cabeçalho, área principal, rodapé)
├── css/styles.css        # Estilos e responsividade
├── data/profissionais.json   # Dados fictícios (mock)
└── js/
    ├── main.js           # Inicialização, rotas e menu
    ├── router.js         # Roteador por hash
    ├── dados.js          # Acesso aos dados (JSON + localStorage)
    ├── filtros.js        # Busca, filtros e ordenação (lógica pura)
    ├── componentes.js    # Componentes de UI reutilizáveis
    ├── utils.js          # Funções utilitárias
    └── views/            # Uma "página" por arquivo (home, catálogo, perfil, sobre)
```

A camada de dados está isolada em `js/dados.js`. A evolução para um backend ou uma API pública, pode ser feito em um módulo posterior.
