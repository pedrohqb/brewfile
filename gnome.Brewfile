################################################################################
# Lista de pacotes recomendados para instalação via Homebrew no GNOME          #
#                                                                              #
# RECOMENDAÇÃO:                                                                #
# Utilize com imagens do Universal Blue com GNOME (Bazzite e Bluefin).         #
# Downloads em https://universal-blue.org/                                     #
#                                                                              #
# INFORMAÇÕES:                                                                 #
# - Se não utilizar imagem do Universal Blue, instale antes o Homebrew         #
#   conforme https://brew.sh/                                                  #
# - Os programas estão divididos em linha de comando e gráficos e, dentro      #
#   de cada parte, por categoria e em ordem alfabética, sem distinção entre    #
#   brew, cask e flatpak.                                                      #
# - Antigravity, ChatGPT, Claude, OneDriveGUI, PDFsam Basic, PJeOffice Pro,    #
#   Tessera, seus drivers e seus assinadores web vêm do FlatPark               #
#   (https://flatpark.org/), não do Flathub. O Bluefin já vem com o FlatPark   #
#   habilitado. Nos demais sistemas, como o brew bundle instala Flatpaks no    #
#   sistema (--system), adicione antes o repositório do FlatPark em modo       #
#   systemwide:                                                                #
#   flatpak remote-add --if-not-exists flatpark \                              #
#     https://dl.flatpark.org/flatpark.flatpakrepo                             #
# - Exclua ou comente o que não for necessário.                                #
# - Uso: brew bundle --file [caminho para gnome.Brewfile]                      #
# - Documentação: https://docs.brew.sh/Brew-Bundle-and-Brewfile                #
#                                                                              #
# Licença: CC0-1.0. Pedro Henrique Quitete Barreto 2026                        #
################################################################################

################################################################################
# PROGRAMAS DE LINHA DE COMANDO                                                #
################################################################################

# Desenvolvimento
brew "gh"                                                                           # GitHub CLI: gerencia repositórios, issues, pull requests e releases do GitHub pelo terminal
brew "node"                                                                         # Node.js: executa JavaScript fora do navegador; inclui o npm, gerenciador de pacotes JavaScript

# Inteligência Artificial
cask "antigravity-cli"                                                              # Antigravity CLI: agente de IA do Google que roda no terminal (comando agy)
cask "claude-code"                                                                  # Claude Code: agente de IA da Anthropic que roda no terminal
cask "codex"                                                                        # Codex: agente de IA da OpenAI que roda no terminal

# Internet e Nuvem
brew "yt-dlp"                                                                       # yt-dlp: baixa vídeos e áudios do YouTube e de centenas de outros sites

# PDF e OCR
brew "ocrmypdf"                                                                     # OCRmyPDF: adiciona camada de texto pesquisável (OCR) a PDFs digitalizados
brew "pdfgrep"                                                                      # pdfgrep: pesquisa texto dentro de arquivos PDF, ao estilo do grep
brew "tesseract-lang"                                                               # Tesseract: motor de OCR com todos os idiomas, inclusive português (usado pelo OCRmyPDF)

# Utilitários
brew "graphicsmagick"                                                               # GraphicsMagick: converte, redimensiona e edita imagens em lote
brew "rdfind"                                                                       # rdfind: localiza arquivos duplicados e pode removê-los ou trocá-los por links
brew "ripgrep"                                                                      # ripgrep: procura texto dentro de arquivos em pastas inteiras, bem mais rápido que o grep
brew "sysbench"                                                                     # sysbench: testa o desempenho de CPU, memória e disco pelo terminal
brew "tree"                                                                         # tree: mostra o conteúdo de pastas e subpastas em forma de árvore no terminal

################################################################################
# PROGRAMAS GRÁFICOS                                                           #
################################################################################

# Áudio e Vídeo
flatpak "org.audacityteam.Audacity"                                                 # Audacity: editor e gravador de áudio multipista
flatpak "org.kde.kdenlive"                                                          # Kdenlive: editor de vídeo não linear, livre e de código aberto
flatpak "com.obsproject.Studio"                                                     # OBS Studio: gravação de tela e transmissão ao vivo

# Comunicação
flatpak "com.discordapp.Discord"                                                    # Discord: chat de voz, vídeo e texto para comunidades
flatpak "org.gnome.Evolution"                                                       # Evolution: cliente de e-mail, contatos e calendário
flatpak "com.github.IsmaelMartinez.teams_for_linux"                                 # Teams for Linux: cliente não oficial do Microsoft Teams
flatpak "org.telegram.desktop"                                                      # Telegram: cliente oficial de mensagens do Telegram
flatpak "com.rtosta.zapzap"                                                         # ZapZap: cliente não oficial do WhatsApp (baseado no WhatsApp Web)
flatpak "us.zoom.Zoom"                                                              # Zoom: videoconferências e reuniões online

# Desenvolvimento
flatpak "org.gnome.meld"                                                            # Meld: compara e mescla arquivos e pastas lado a lado

# Escritório e PDF
flatpak "net.cozic.joplin_desktop"                                                  # Joplin: notas e tarefas em Markdown, com sincronização
flatpak "org.libreoffice.LibreOffice"                                               # LibreOffice: suíte de escritório livre e completa (alternativa ao Microsoft Office)
flatpak "org.onlyoffice.desktopeditors"                                             # ONLYOFFICE: suíte de escritório com alta fidelidade aos formatos do Microsoft Office
flatpak "com.github.jeromerobert.pdfarranger"                                       # PDF Arranger: junta, divide, gira, recorta e reordena páginas de PDFs
flatpak "org.pdfsam.basic", remote: "flatpark"                                      # PDFsam Basic: divide, junta, gira, mistura e extrai páginas de PDFs (pacote comunitário do FlatPark)

# Estudo e Leitura
flatpak "info.bibletime.BibleTime"                                                  # BibleTime: estudo da Bíblia com traduções, comentários e dicionários

# Gravação de Mídias
flatpak "org.gnome.Brasero"                                                         # Brasero: grava CDs, DVDs e Blu-rays
flatpak "io.gitlab.adhami3310.Impression"                                           # Impression: grava imagens de sistema em pendrives e cartões de memória

# Imagens e Fotografia
flatpak "org.gimp.GIMP"                                                             # GIMP: editor de imagens avançado (alternativa ao Adobe Photoshop)
flatpak "com.github.PintaProject.Pinta"                                             # Pinta: editor de imagens simples (alternativa ao Paint)
flatpak "org.gnome.Shotwell"                                                        # Shotwell: organizador e visualizador de fotos

# Inteligência Artificial
flatpak "com.google.Antigravity", remote: "flatpark"                                # Antigravity: central de agentes de IA do Google (pacote comunitário do FlatPark)
flatpak "com.openai.ChatGPT", remote: "flatpark"                                    # ChatGPT: aplicativo do ChatGPT e do Codex, da OpenAI (pacote comunitário do FlatPark)
flatpak "com.anthropic.ClaudeDesktop", remote: "flatpark"                           # Claude: aplicativo do Claude, assistente de IA da Anthropic (pacote comunitário do FlatPark)

# Internet e Nuvem
flatpak "com.brave.Browser"                                                         # Brave: navegador focado em privacidade, com bloqueio de anúncios
flatpak "org.gnome.Connections"                                                     # Connections: cliente de área de trabalho remota (RDP e VNC) do GNOME
flatpak "org.mozilla.firefox"                                                       # Firefox: navegador livre da Mozilla
flatpak "io.github.bpozdena.OneDriveGUI", remote: "flatpark"                        # OneDriveGUI: sincroniza pastas com o Microsoft OneDrive, com o OneDrive Client for Linux embutido (pacote comunitário do FlatPark)
flatpak "org.qbittorrent.qBittorrent"                                               # qBittorrent: cliente BitTorrent livre e sem anúncios

# Música e Rádio
flatpak "de.haeckerfelix.Shortwave"                                                 # Shortwave: rádio pela internet, com milhares de estações
flatpak "com.spotify.Client"                                                        # Spotify: streaming de músicas e podcasts

# Segurança e Senhas
flatpak "org.keepassxc.KeePassXC"                                                   # KeePassXC: gerenciador de senhas offline e de código aberto
flatpak "br.jus.cnj.PJeOfficePro", remote: "flatpark"                               # PJeOffice Pro: assinador digital do CNJ para o PJe e outros sistemas judiciais (pacote comunitário do FlatPark)
flatpak "io.github.pedrohqb.Tessera", remote: "flatpark"                            # Tessera: central de tokens e certificados digitais para os aplicativos em Flatpak, com o OpenSC embutido (FlatPark)
flatpak "io.github.pedrohqb.Tessera.Driver.ePass2003", remote: "flatpark"           # Tessera, driver ePass2003: tokens Feitian ePass2003 formatados pelo programa da Feitian (FlatPark; instale só o driver do seu token)
flatpak "io.github.pedrohqb.Tessera.Driver.SafeNet", remote: "flatpark"             # Tessera, driver SafeNet: tokens SafeNet eToken e cartões IDPrime (FlatPark; instale só o driver do seu token)
flatpak "io.github.pedrohqb.Tessera.Driver.SafeSign", remote: "flatpark"            # Tessera, driver SafeSign: tokens GD Burti e outros StarSign (FlatPark; instale só o driver do seu token)
flatpak "io.github.pedrohqb.Tessera.Driver.SerproID", remote: "flatpark"            # Tessera, driver SerproID: certificado em nuvem do Serpro (FlatPark; instale só o driver do seu token)
flatpak "io.github.pedrohqb.Tessera.Signer.WebPKI", remote: "flatpark"              # Tessera, assinador Web PKI: Lacuna Web PKI para os navegadores em Flatpak (FlatPark; depois, rode o comando de cada navegador mostrado no Tessera)
flatpak "io.github.pedrohqb.Tessera.Signer.SoftplanWebSigner", remote: "flatpark"   # Tessera, assinador Softplan WebSigner: WebSigner da Softplan (e-SAJ) para os navegadores em Flatpak (FlatPark; depois, rode o comando de cada navegador mostrado no Tessera)
flatpak "io.github.pedrohqb.Tessera.Signer.CertisignWebSigner", remote: "flatpark"  # Tessera, assinador Certisign WebSigner: WebSigner da Certisign para os navegadores em Flatpak (FlatPark; depois, rode o comando de cada navegador mostrado no Tessera)

# Sistema e Manutenção
flatpak "com.mattjakeman.ExtensionManager"                                          # Extension Manager: instala e gerencia extensões do GNOME Shell
flatpak "com.github.tchx84.Flatseal"                                                # Flatseal: ajusta as permissões dos aplicativos Flatpak
flatpak "it.mijorus.gearlever"                                                      # Gear Lever: integra e gerencia AppImages no menu de aplicativos
flatpak "io.github.flattool.Ignition"                                               # Ignition: gerencia os aplicativos e comandos que abrem ao iniciar a sessão
flatpak "io.missioncenter.MissionCenter"                                            # Mission Center: monitor de CPU, memória, disco, rede, GPU e processos

# Virtualização e Contêineres
flatpak "com.usebottles.bottles"                                                    # Bottles: executa programas do Windows (.exe) via Wine
flatpak "com.ranfdev.DistroShelf"                                                   # DistroShelf: interface gráfica para gerenciar contêineres do Distrobox
flatpak "org.virt_manager.virt-manager"                                             # virt-manager: interface gráfica para gerenciar máquinas virtuais (QEMU/KVM)
flatpak "org.virt_manager.virt_manager.Extension.Qemu"                              # virt-manager QEMU: extensão que fornece o QEMU ao virt-manager em Flatpak
