<div align="center">

# HMM Revive 2.0

**Jogue *Heavy Metal Machines* novamente — Salas na Nuvem (SP-XXXX), LAN/VPN, Builds 2021 / 2017 / 2016, Mods 2.0, Replays com Chat e Emotes, Editor de Mapas 3D e muito mais.**

[![Última Release](https://img.shields.io/github/v/release/RickyMartinLutherKing/hmmrevive2.0?color=f59e0b&label=vers%C3%A3o&style=for-the-badge)](https://github.com/RickyMartinLutherKing/hmmrevive2.0/releases/latest)
[![Plataforma](https://img.shields.io/badge/plataforma-Windows%20x64-2563eb?style=for-the-badge)](#requisitos)
[![Servidor SP](https://img.shields.io/badge/Nuvem%20SP-Relay%20%2B%20P2P%20Direto-16a34a?style=for-the-badge)](#salas-na-nuvem-e-lanvpn)
[![Discord](https://img.shields.io/badge/Discord-Metal%20City%20BR-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/abJ3sMm5AF)

**[🇺🇸 Read in English (README.md)](README.md)** · **[⬇️ Baixar Última Versão](https://github.com/RickyMartinLutherKing/hmmrevive2.0/releases/latest)** · **[💬 Discord Metal City BR](https://discord.gg/abJ3sMm5AF)** · **[🛠️ Criar Mods e Carros com IA](#crie-seus-pr%C3%B3prios-mods-e-carros-com-ia)**

</div>

---

## Sobre

O **HMM Revive 2.0** traz o *Heavy Metal Machines* de volta em servidores privados da comunidade — gratuito e não oficial.  
Ele **não** distribui arquivos protegidos do jogo: cria uma cópia segura e isolada em `.\instance` a partir da **sua própria** instalação, deixando a pasta original da Steam 100% intacta.

---

## Novidades e Recursos (v2.0.8.8)

| Recurso | Descrição |
| --- | --- |
| **☁️ Salas na Nuvem (`SP-XXXX`) + P2P Direto** | Servidor dedicado em São Paulo com conexão direta automática por jogador — sem precisar de VPN. Testado nas builds **2021, Set/2017 e Out/2016** (`clockSync` remoto corrigido). |
| **🔒 Senha ≠ Ocultar Sala** | Salas com senha **continuam visíveis** em *Jogar → Partidas* com cadeado (`🔒 senha`) por padrão. Marque **Ocultar sala** apenas para entrada só pelo código `SP-XXXX`. O host agora também vê **Sua sala** no topo de *Partidas*. |
| **🔄 Sincronização ao Vivo no Lobby** | Trocas com `/car`, skins dos jogadores e **nome, carro e skin ao vivo** dos bots atualizam automaticamente no lobby durante a partida. |
| **🎥 Replays (`.hmm`) com Emotes e Chat** | Emotes corrigidos no modo replay (funciona até em `.hmm` antigos) e novos replays gravam e reproduzem o **chat da partida** (tags Todos/Time e cores dos times), além das trocas de `/car`. |
| **🕰️ Builds 2021, Set/2017 e Out/2016** | Variantes de 2021 **lado a lado** com os carros atuais, mais builds opcionais **Set/2017** (FPS e tela cheia corrigidos) e **Out/2016** (trava de 20 FPS corrigida e WASD opcional). |
| **🧩 Carros Customizados Opcionais** | O núcleo do jogo volta a ser 100% limpo, oficial e sem lag. Carros customizados ficam apenas como **mods externos opcionais** em `custom_cars\`. |
| **🚫 Filtro e Bloqueio de Carros** | Ligue/desligue carros atuais, 2021 e customizados, e bloqueie carros específicos no Draft, `/car` e bots. |
| **👀 10 Vagas de Espectador & Troca de Time** | Até 10 espectadores ao vivo; troque de time ou assuma bots no meio da partida (bug de carros invisíveis ao reconectar após `/car` + troca de time corrigido). |
| **🗺️ Editor de Mapas 3D** | Personalize arenas com assets nativos do jogo usando o `HMM_Mapa_Editor.exe` (`custom_maps\`), abrindo em primeiro plano. |
| **🤖 Bots Insano & Treino Solo** | IA A* renovada, velocidade de alcance configurável (padrão `0%`) e partida solo sem bots inimigos. |
| **🎨 Mods 2.0 & FastDL** | Skins independentes, áudio FMOD de motor/habilidades, VFX isolados (`palette_v1`), cards de loading, sprays PNG e sync SHA-256. |
| **💬 UX e Comunidade** | Ícone do Discord **Metal City BR** na barra superior + card na aba **Ajuda**, Ajuda atualizada para a 2.0, confirmação limpa ao fechar na sala, rollback e auto-updater SHA-256. |

---

## Requisitos

1. **Heavy Metal Machines** instalado pela Steam (ou uma cópia local da pasta do jogo). A Steam **não** precisa ficar aberta.
2. **VPN opcional** *(apenas para entrar em salas hospedadas no PC de um amigo — não precisa em Salas na Nuvem, rede local ou Solo)*:
   - [Radmin VPN](https://www.radmin-vpn.com) *(mais simples)*
   - [Tailscale](https://tailscale.com/download)
   - [ZeroTier](https://www.zerotier.com)

---

## Instalação

### Opção A — Instalador Windows *(Recomendado)*
1. Baixe **`HMM-Revive-Setup-2.0.8.8.exe`** na página de [Releases](https://github.com/RickyMartinLutherKing/hmmrevive2.0/releases/latest).
2. Execute o instalador:
   - Detecta automaticamente sua instalação da Steam e versões antigas do Revive (atualiza sem perder configurações ou mods).
   - Cria atalho na Área de Trabalho e oferece configuração inicial opcional (nick, emotes e preferências).
   - Escolha sempre uma pasta simples **sem acentos ou caracteres especiais** (ex.: `C:\HMM-Revive`).

### Opção B — Pacote Portátil (`.zip`)
1. Baixe **`HMM-Revive-2.0.8.8.zip`** e extraia em uma pasta simples como `C:\HMM-Revive`.
   > **Importante:** se o seu usuário do Windows tiver acento (ex.: `João`), **não** execute dentro de `Downloads` ou `Desktop` — o Unity pode fechar o jogo ao abrir.
2. Abra o **`HMM-Revive.exe`**. Na primeira execução ele cria a cópia isolada em `.\instance` sem tocar na Steam.

O launcher abre em **modo janela** por padrão. Ao fechar a janela estando dentro de uma sala, ele pergunta se você deseja sair da sala e encerrar definitivamente para não ficar preso em segundo plano.

---

## Salas na Nuvem e LAN/VPN

- **Salas na Nuvem (`SP-XXXX`):** crie ou entre direto pela aba **Hospedar / Jogar**, sem Radmin nem abrir portas. Funciona para **2021**, **Set/2017** e **Out/2016**. Se o roteador permitir conexão direta com o host, vai P2P; caso contrário passa automaticamente pelo Relay de São Paulo na mesma partida.
- **Senha vs. Ocultar Sala:** marque **Exigir senha** para proteger a sala mantendo ela visível em *Partidas* (`🔒 senha`). Marque **Ocultar sala** apenas para entrada exclusiva pelo código `SP-XXXX`.
- **Hospedagem Local no PC:** clique em **"Configurar Firewall"** uma vez na aba Hospedar para liberar:
  - Jogo: `UDP 9696`
  - Sala: `TCP 9697` / `UDP 9697`
- **Tailscale ACL** *(caso compartilhe pelo Tailscale)*:
  ```json
  "grants": [
    { "src": ["autogroup:member"], "dst": ["*"], "ip": ["*"] },
    { "src": ["autogroup:shared"], "dst": ["*"], "ip": ["udp:9696", "tcp:9697", "udp:9697"] }
  ]
  ```

---

## Recursos da Sala

- **Sala Simples vs. Personalizada:** começa enxuta (Arena, Bots e Início automático); marque **Sala personalizada** para liberar todas as opções avançadas.
- **Arenas e Regras:** Santa God Arena Natalina, Metal God Arena 2021, **Anti-Gol Contra opcional** em todos os mapas, Pontos para vencer, Respawn (`0–15s`), Grid de Largada (`#1–#4`), Orbs de Cura, Velocidade da Bola (`0.5x–3.0x`), **Modo 2017** opcional, Auto-Regeneração fora de combate e Presets de partida.
- **Balanceamento Fino:** cooldown global e por habilidade, dano/cura por valor exato e ajuste de status dos carros.
- **Draft de Torneio:** pick & ban em tela cheia com sugestões de ban, troca de posição/carro e preenchimento automático de bots por função.
- **Times e Sprays Customizados:** Nome, Tag e Logo próprios para Time Azul e Vermelho, além de Sprays PNG personalizados (`F1–F3`, `F9` ou `/spray`).
- **Discord Rich Presence:** mostra build, arena, modo e sala direto no seu perfil do Discord.

---

## Comandos no Chat da Partida

| Comando | Ação |
| --- | --- |
| `/cars` | Lista todos os carros disponíveis |
| `/car <nome>` | Troca seu carro (ao morrer ou entre rounds; sincroniza ao vivo no lobby) |
| `/skins` | Lista as skins do carro atual |
| `/skin <número/nome>` | Troca a skin (ao morrer ou entre rounds; sincroniza ao vivo no lobby) |
| `/ballspeed` | Mostra a velocidade atual da bola |
| `/ballspeed <valor>` | *(Host)* Muda a velocidade da bola na hora (ex.: `/ballspeed 1.5`) |
| `/sprays` | Lista os sprays disponíveis (ou `/sprays <filtro>`) |
| `/spray <nome/N°>` | Troca o spray equipado na hora |

---

## Mods 2.0 e Carros Customizados (Opcionais)

### Como instalar um Mod
1. **Pelo Launcher *(Recomendado)*:** aba **Mods** → **Importar Pacote (`.zip`)**.
2. **Pelo FastDL:** entre na sala de um amigo com mods ativos e clique em **Sincronizar** no banner (checagem SHA-256 automática).
3. **Manual:** coloque a pasta do mod (com `mod.json`) em `custom_mods\`, atualize na aba **Mods** e clique em **Aplicar Mods**.

### Como instalar um Carro Customizado Opcional
- Na v2.0.8.8 nenhum carro customizado vem embutido no pacote oficial.
- Coloque a pasta de qualquer carro compatível (com `car.json`) dentro de `custom_cars\`.
- O launcher confere automaticamente quem na sala tem cada carro antes de iniciar. *(Por segurança, o FastDL não baixa `.dll` externas automaticamente.)*

---

## Crie seus próprios Mods e Carros com IA

Todo pacote já vem com regras, guias e modelos prontos para qualquer IA (**Antigravity, Claude Code, Cursor, Codex**, etc.) criar conteúdo limpo, leve em FPS e compatível com futuras atualizações:

- **`AGENTS.md` e `CLAUDE.md`** *(raiz)* — Regras obrigatórias de sombra, cores de time, performance zero-GC, segurança do respawn, HUD e arquivos proibidos.
- **`Create_Mods_With_AI\`**:
  - `GUIA_CRIAR_CARROS_COM_IA_PT-BR.md` — Novos carros jogáveis (`IDs 24..199`, `car.json`, `OnBotTick`)
  - `GUIA_CRIAR_MODS_COM_IA_PT-BR.md` / `GUIDE_CREATE_MODS_WITH_AI_EN.md` — Skins, áudio FMOD, VFX e cards de loading
  - `PROMPT_IA_PT-BR.txt` / `PROMPT_AI_EN.txt` — Prompts prontos para copiar e colar
  - `car_template.json`, `mod_template.json`, `audio_config_template.json`, `vfx_palette_template.txt`

> **Regra de ouro:** nunca edite `HmmRevive.dll`, `HMM-Revive.exe`, `Patcher.exe`, `skins.txt`, arquivos `*_content.hmm` / `.bank` compartilhados ou a pasta original da Steam.

---

## Resolução de Problemas e Logs

- **O jogo fecha logo ao abrir?** Mova a pasta para um caminho **sem acentos** (ex.: `C:\HMM-Revive`).
- **Amigos não conseguem entrar na sala local?** Clique em **"Configurar Firewall"** em Hospedar e confirme se todos estão na mesma VPN (ou use uma Sala na Nuvem).
- **Mod não apareceu?** Confirme se está ativado em **Mods**, feche o jogo e clique em **Aplicar Mods**.
- **Precisa de ajuda ou quer reportar bug?** Entre no **[Discord Metal City BR](https://discord.gg/abJ3sMm5AF)**, informe a versão do launcher e envie:
  - `launcher-settings.log`
  - `instance\hmmrevive-client-*.log` *(arquivo mais novo)*
  - `instance\hmmrevive-server-9696.log` e `instance\server_unity_9696.log` *(host)*

---

<div align="center">
  <sub>Projeto comunitário não oficial — sem vínculo com Hoplon Infotainment ou Steam. Os arquivos originais do jogo pertencem aos seus respectivos detentores.</sub>
</div>
