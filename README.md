# Godot Game Template

Template mínimo para novos jogos em **Godot 4.7.2** (GDScript, renderer **Mobile**).
Contém só o que o Godot gera num projeto novo, uma cena inicial e presets de
export para **macOS, Windows, Linux e Android**, mais uma CI que garante que o projeto
continua compilando.

```
.github/workflows/build.yml  # CI: importa e exporta para as 4 plataformas
export_presets.cfg           # presets de export (sem credenciais)
project.godot                # configuração do projeto
main.tscn / main.gd          # cena inicial
icon.svg                     # ícone padrão do Godot
.gitignore .gitattributes .editorconfig   # gerados pelo Godot (+ /build/ ignorado)
```

> Os arquivos `*.import` e `*.uid` são gerados pelo Godot e **devem ser commitados**.
> A pasta `.godot/` (cache) e `build/` (saída dos exports) são ignoradas.

---

## 1. Instalação

### Godot (editor)
1. Baixe o **Godot 4.7.2 – Standard** (não o `.NET`, a menos que vá usar C#):
   - Página oficial: <https://godotengine.org/download>
   - Versões específicas: <https://github.com/godotengine/godot-builds/releases/tag/4.7.2-stable>
     (`Godot_v4.7.2-stable_macos.universal.zip`, `..._win64.exe.zip`, `..._linux.x86_64.zip`)
2. O Godot é portátil: basta descompactar e abrir.
   - **macOS:** mova o `Godot.app` para `~/Applications` (ou `/Applications`). Para ter o comando
     `godot` no terminal:
     `ln -s ~/Applications/Godot.app/Contents/MacOS/Godot ~/.local/bin/godot`
   - **Windows / Linux:** coloque o executável numa pasta do `PATH` com o nome `godot`.
3. Confira: `godot --version` → `4.7.2.stable.official...`

> Tem projetos em versões diferentes? Mantenha um app por versão
> (ex.: `Godot_4.6.2.app`, `Godot_4.7.2.app`). Abrir um projeto numa versão mais nova
> **converte** o projeto, e não tem volta.

### Export templates (necessário para compilar)
- **Pelo editor:** `Editor > Manage Export Templates… > Download and Install`.
- **Manual / offline:** baixe `Godot_v4.7.2-stable_export_templates.tpz` da mesma página de
  releases e use `Install from File` na mesma janela. Também dá para descompactar o `.tpz` (é um zip)
  e renomear a pasta `templates/` para `4.7.2.stable` dentro de:
  - macOS: `~/Library/Application Support/Godot/export_templates/`
  - Windows: `%APPDATA%\Godot\export_templates\`
  - Linux: `~/.local/share/godot/export_templates/`

### Android (só se for exportar para Android)
1. Instale o **JDK 17** (ex.: [Temurin](https://adoptium.net/)) e o **Android SDK**
   (via Android Studio, ou command-line tools com `platform-tools`, `build-tools` e `platforms`).
2. No Godot: `Editor > Editor Settings > Export > Android`, preencha `Java SDK Path` e
   `Android SDK Path`. (Se `JAVA_HOME` e `ANDROID_HOME` estiverem definidos na primeira
   execução do editor, ele preenche sozinho.)
3. A keystore de **debug** é criada automaticamente pelo editor. Para a **release**, veja a
   seção 3.

---

## 2. Criar um projeto a partir deste template

```bash
gh repo create meu-jogo --private --template milrren/godot-game-template --clone
cd meu-jogo
```
(ou use o botão **Use this template** no GitHub)

Depois:
1. Abra o projeto no Godot (`godot -e` na pasta, ou `Import` no Project Manager).
2. `Project > Project Settings > Application > Config > Name`: troque o nome do jogo.
3. Troque o `icon.svg` pelo ícone do jogo.
4. Em `Project > Export`, ajuste em cada preset o nome e o identificador do app
   (`application/bundle_identifier` no macOS, `package/unique_name` no Android:
   `com.suaempresa.meujogo`).
5. Atualize este README com a descrição do jogo.

### Organização sugerida
Crie as pastas **quando precisar**, sem deixar pastas vazias no repo:
```
scenes/    # .tscn agrupadas por domínio (ui/, levels/, characters/...)
scripts/   # .gd que não pertencem a uma cena (autoloads/, components/...)
assets/    # sprites/, audio/, fonts/ — com as licenças de terceiros junto
resources/ # .tres
addons/    # plugins (padrão do Godot)
```
Convenção do [style guide oficial](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html):
arquivos e pastas em `snake_case`, `class_name` em `PascalCase`. Mova os arquivos
**pelo FileSystem do editor**, que atualiza as referências.

---

## 3. Rodar e compilar

### Rodar
```bash
godot -e          # abre o editor no projeto
godot             # roda o jogo (cena principal: main.tscn)
```

### Compilar (exportar) pela linha de comando
Os nomes dos presets estão em `export_presets.cfg`. Na primeira vez, ou depois de um clone,
importe os assets:
```bash
godot --headless --import

mkdir -p build/macos build/windows build/linux build/android
godot --headless --export-release "macOS"           build/macos/game.zip
godot --headless --export-release "Windows Desktop" build/windows/game.exe
godot --headless --export-release "Linux"           build/linux/game.x86_64
godot --headless --export-debug   "Android"         build/android/game.apk
```
`--export-release` gera o build final. `--export-debug` gera um build com depuração. O comando
retorna código ≠ 0 se o export falhar.

Observações:
- **macOS:** o build sai **sem assinatura** (`.zip` com o `.app`). Para distribuir, configure
  `codesign`/`notarization` no preset.
- **Windows:** sem assinatura e sem `rcedit` (o ícone do `.exe` fica o padrão). Para trocar,
  configure `Editor Settings > Export > Windows > rcedit`.
- **Android release:** gere uma keystore **fora do repositório** e passe as credenciais por
  variáveis de ambiente, para que nunca fiquem no `export_presets.cfg`:
  ```bash
  keytool -genkeypair -v -keystore ~/keys/meujogo-release.keystore -alias meujogo \
    -keyalg RSA -keysize 2048 -validity 10000
  export GODOT_ANDROID_KEYSTORE_RELEASE_PATH=~/keys/meujogo-release.keystore
  export GODOT_ANDROID_KEYSTORE_RELEASE_USER=meujogo
  export GODOT_ANDROID_KEYSTORE_RELEASE_PASSWORD='***'
  godot --headless --export-release "Android" build/android/game.apk
  ```
  Para a Google Play, use AAB: marque `gradle_build/use_gradle_build` e
  `gradle_build/export_format = AAB` no preset (requer `Project > Install Android Build Template`).

### CI
`.github/workflows/build.yml` roda em todo push na `main` e em todo PR. Ele importa o projeto,
exporta as 4 plataformas, falha se houver erro de script e publica os builds como
artifact `builds` na execução do Actions.

---

## 4. Atualizar a versão do Godot do projeto

Exemplo: 4.7 → 4.8. Faça isso numa **branch própria**, com a árvore de trabalho limpa.

1. **Leia o guia de migração** da versão nova (quebras de compatibilidade):
   <https://docs.godotengine.org/en/stable/tutorials/migrating/index.html> e as release notes em
   <https://godotengine.org/releases/>.
2. **Instale o editor novo ao lado do antigo** (seção 1) e os **export templates** da nova versão.
3. **Abra o projeto no editor novo.** Ele avisa que vai converter o projeto: aceite.
   O `project.godot` passa a ter `config/features=PackedStringArray("4.8", "Mobile")`.
4. Rode **`Project > Tools > Upgrade Project Files…`**. Isso regrava todas as cenas e recursos
   no formato novo e gera os `.uid` que faltarem.
5. Rode o jogo e corrija os avisos e erros do painel **Output / Debugger**.
6. **Atualize a versão em todos os lugares:**
   - [ ] `.github/workflows/build.yml` → `GODOT_VERSION: 4.8.x`
   - [ ] `README.md` → versão citada no topo e na seção 1
   - [ ] `project.godot` → `config/features` (o editor faz sozinho no passo 3)
7. Teste os exports localmente (seção 3), então faça commit de **tudo** que mudou (incluindo
   `.uid`, `.import` e `export_presets.cfg`, porque o editor pode adicionar opções novas) e abra o PR.
   A CI valida com a versão nova.

> Para atualizar só o patch (ex.: 4.7.2 → 4.7.3), normalmente basta instalar o editor e os
> templates novos e trocar `GODOT_VERSION` no workflow.

---

## 5. Trazer melhorias do template para um projeto já criado

Repositórios criados por template não compartilham histórico com ele. Para puxar uma mudança
específica (ex.: a CI atualizada):
```bash
git remote add template https://github.com/milrren/godot-game-template.git
git fetch template
git checkout template/main -- .github/workflows/build.yml   # traz um arquivo específico
# ou: git cherry-pick <commit>   (pode exigir resolver conflitos)
```
