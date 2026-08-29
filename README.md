# 🎮 Godot Game Template

Template reutilizável para começar qualquer novo jogo em Godot 4.6 com uma
estrutura de pastas, convenções e fluxo de Git já prontos. Objetivo: gastar
tempo com **gameplay e narrativa**, não reinventando organização de projeto
a cada novo jogo.

---

## ✅ Checklist de estruturação

### 1. Instalação e setup da engine
- [ ] Baixar o Godot 4.6 (versão **Standard**, não a `.NET`, a menos que você
      pretenda usar C#) em godotengine.org
- [ ] Extrair e abrir o executável — não precisa instalar, é portátil
- [ ] Em `Editor > Editor Settings`, definir a pasta de projetos padrão
- [ ] Instalar o Android SDK/Java **apenas quando for exportar** (Semana 4 do
      seu plano de 30 dias) — não é necessário para desenvolver

### 2. Criar o repositório Git
- [ ] `git init` na pasta do projeto (ou `git clone` deste template)
- [ ] Criar o repositório remoto no GitHub/GitLab **antes** do primeiro commit
- [ ] Confirmar que o `.gitignore` (incluído neste template) está na raiz
      **antes** do primeiro `git add` — isso evita versionar `.godot/`,
      caches de import e builds
- [ ] Primeiro commit: `git commit -m "chore: estrutura inicial do projeto"`
- [ ] Criar branch de trabalho (`git checkout -b feature/prototipo-inicial`)
      e manter `main`/`master` sempre estável

### 3. Estrutura de pastas (já criada neste template)
```
/addons/                 → plugins de terceiros (ex: dialogue system)
/assets/
  /sprites/              → imagens, spritesheets, atlas
  /audio/
    /sfx/                → efeitos sonoros
    /music/              → trilha sonora
  /fonts/                → fontes customizadas
  /ui/                   → ícones e elementos de interface
/scenes/
  /main/                 → cena raiz / gerenciador de jogo
  /levels/               → fases/níveis
  /ui/                   → menus, HUD, telas
  /characters/           → player, inimigos, NPCs
/scripts/
  /autoloads/            → singletons globais (GameManager, AudioManager)
  /components/           → scripts reutilizáveis (Health, Hitbox, etc.)
  /utils/                → helpers e funções puras
/resources/              → arquivos .tres (recursos customizados)
```
**Por que isso importa:** manter assets, cenas e scripts em pastas paralelas
(em vez de uma pasta por "feature") é a convenção mais comum em projetos
Godot de mercado e facilita encontrar qualquer coisa em segundos.

### 4. Configuração inicial do projeto no Godot
- [ ] Abrir o `project.godot` (já incluso) e renomear `config/name`
- [ ] Definir a cena principal (`run/main_scene`) depois de criar sua
      primeira cena em `scenes/main/`
- [ ] Configurar resolução/orientação para mobile (já pré-configurado como
      portrait 720×1280 — ajuste conforme o gênero do jogo)
- [ ] Trocar o `icon.svg` padrão pelo ícone do seu jogo
- [ ] Em `Project > Project Settings > Rendering`, confirmar que o método é
      **Mobile** (melhor performance/bateria em celular)

### 5. Convenções de nomenclatura
- [ ] Arquivos e pastas: `snake_case` (`player_controller.gd`, `main_menu.tscn`)
- [ ] Classes/Nodes customizados: `PascalCase` (`class_name PlayerController`)
- [ ] Sinais: verbo no passado (`signal health_depleted`)
- [ ] Constantes: `SCREAMING_SNAKE_CASE`
- [ ] Manter **1 cena = 1 script** com o mesmo nome, na mesma pasta

### 6. Organização de cenas e autoloads
- [ ] Criar uma cena `main.tscn` em `scenes/main/` que gerencia troca de telas
- [ ] Registrar singletons em `Project > Project Settings > Autoload`
      (ex: `GameManager`, `AudioManager`, `SaveManager`) apontando para
      scripts em `scripts/autoloads/`
- [ ] Nunca usar `get_node("../../...")` para acessar autoloads — sempre
      referenciar pelo nome do singleton diretamente

### 7. Adicionando assets visuais
- [ ] Colocar sprites brutos em `assets/sprites/`, organizados em
      subpastas por personagem/objeto (`assets/sprites/player/`)
- [ ] Ao importar, revisar o painel **Import** (filtro, compressão) antes de
      colocar o asset numa cena — evita retrabalho depois
- [ ] Para sprites com múltiplos frames, usar `AnimatedSprite2D` com
      `SpriteFrames`, não trocar textura via script manualmente
- [ ] Assets de terceiros (ex: Kenney.nl) devem manter o arquivo de licença
      original numa pasta `assets/_licenses/` — importante para publicar

### 8. Adicionando efeitos sonoros e música
- [ ] Criar Audio Buses em `Project > Project Settings > Audio Buses`:
      `Master → Music` e `Master → SFX` (permite controle de volume
      separado, essencial para qualquer jogo publicado)
- [ ] Efeitos sonoros: `AudioStreamPlayer` (2D se precisar de posição espacial)
- [ ] Música: um único `AudioStreamPlayer` no `AudioManager` (autoload),
      nunca um player por cena — evita corte abrupto ao trocar de tela
- [ ] Preferir `.ogg` para música (compressão) e `.wav` para efeitos curtos
      (sem latência de descompressão)

### 9. Controle de versão (boas práticas de commit)
- [ ] Seguir Conventional Commits: `feat:`, `fix:`, `chore:`, `docs:`,
      `art:` (para adição de assets)
- [ ] Commits pequenos e frequentes — cada mecânica/feature isolada
- [ ] Nunca commitar a pasta `.godot/` (cache) nem builds exportados
      (já cobertos pelo `.gitignore`)
- [ ] Se os assets de imagem/áudio ficarem pesados, considerar Git LFS:
      `git lfs track "*.png" "*.wav" "*.ogg"`

### 10. Preparando o export (Android/Google Play)
- [ ] Instalar templates de export em `Editor > Manage Export Templates`
- [ ] Criar o preset em `Project > Export > Android`
- [ ] Gerar/configurar o keystore de assinatura (**nunca commitar** — já
      coberto no `.gitignore`)
- [ ] Guardar o keystore e senhas fora do repositório (gerenciador de senhas
      ou variável de ambiente/secret do CI)

### 11. Documentação mínima do jogo
- [ ] Renomear a seção abaixo deste checklist com o nome/descrição real do
      jogo antes de publicar o repositório
- [ ] Manter um `CHANGELOG.md` simples conforme o jogo evolui

---

## 🔁 Como reutilizar este template em um novo jogo
1. No GitHub, use **"Use this template"** (ou `git clone` + remover o
   histórico com `rm -rf .git && git init`)
2. Renomear `config/name` no `project.godot`
3. Substituir `icon.svg`
4. Seguir o checklist acima a partir do passo 4

---

## 📌 Próximo passo
Depois de estruturado, o desenvolvimento segue o fluxo do
[plano de 30 dias]: protótipo com placeholders → conteúdo real → polimento →
publicação.
