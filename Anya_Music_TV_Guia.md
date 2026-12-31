# Anya Music 2.3 — edição Android TV 1

Base: Anya Music 2.3 (InterTune 0.13.7). Versão interna `2.3-TV.1`, código 113, pacote `dev.iuri.anyatune.tv`.

## Instalação

Use `Anya_Music_TV_2.3.apk` em uma TV com **Android TV/Google TV 7.0 ou posterior**. O APK universal contém ARMv7, ARM64, x86 e x86_64; o instalador escolhe a arquitetura da TV. Não exige root nem serviços especiais no celular. A marca TCL, sozinha, não informa a versão do Android: confira-a em Configurações da TV → Sobre, caso a instalação seja recusada.

Transfira o APK para a TV por USB ou pelo método de envio de arquivos que você utiliza, abra-o no gerenciador de arquivos e permita a instalação dessa origem quando o Android solicitar. O aplicativo aparece na tela inicial como **Anya Music TV**, com banner próprio.

A edição TV tem pacote próprio e guarda sua biblioteca e sua sessão de login. A instalação do aplicativo de celular não transfere automaticamente essas informações para o pacote TV.

## Controle remoto

- Setas: mover o destaque; OK: abrir ou executar; Voltar: fechar o diálogo ou voltar à tela anterior.
- Menu lateral: Buscar, Minhas músicas, Playlists do YouTube, Pastas e USB, Player e letra, Configurações.
- As teclas de mídia reproduzir, pausar, anterior, próxima, avançar e retroceder são reconhecidas quando o controle as oferece.
- No player, use −10s/+10s. Com o foco no tempo da música, esquerda/direita também retrocedem/avançam. OK no tempo permite informar uma posição.
- O botão **Letra** fica ao lado do coração. O menu **•••** reúne as opções adicionais.
- “Ampliar letra” reserva mais espaço para o texto. Nas letras sincronizadas, escolher uma linha pula para o tempo dessa linha.

## Idiomas e tradução

Em **Configurações → Letra · tradução → Escolher idioma**, selecione um ou dois idiomas, na ordem desejada, e salve. Ative **Tradução online** após ler o aviso mostrado no aplicativo.

O botão Letra alterna: desativada → original → idioma 1 → idioma 2, quando houver → desativada. Com apenas um idioma, o segundo idioma é omitido. “Tradução embaixo da original” permite mostrar os dois textos juntos ou somente o traduzido.

A TV usa o serviço online **MyMemory/Translated**, com consultas HTTPS e limite gratuito anunciado de 5.000 caracteres por dia. O texto consultado é enviado ao serviço, que tem termos e política próprios. A consulta é opcional; a original é preservada. A identificação do idioma roda no aparelho. Trechos repetidos são reutilizados e traduções concluídas ficam em cache local, limitado a aproximadamente 16 MB entre os dois caches. Desativar a consulta online impede novas consultas; resultados já concluídos podem ser reutilizados sem conexão.

O SDK Google ML Kit Translation da edição de celular não está incluído nem é executado nesta edição: suas diretrizes exigem autorização prévia do Google para uso em TVs. Não são baixados modelos de tradução do Google nesta edição. Consulte [TRANSLATION_NOTICES.md](TRANSLATION_NOTICES_TV.md).

## Arquivos, pastas e downloads

Em **Pastas e USB → Permitir e atualizar**, conceda o acesso às músicas e atualize a lista. O armazenamento USB precisa estar montado e o catálogo de mídia do Android TV precisa ter identificado seus áudios. Pastas vazias ou sem áudio indexado não aparecem como pastas musicais. **Importar arquivo** permite selecionar um áudio pelo seletor do Android; a importação mantém uma cópia dos bytes originais na área do aplicativo.

O download mantém o formato original de áudio, com capa, título e artista, sem conversão obrigatória para MP3. A qualidade de reprodução e de download começa em máxima. A pasta padrão é **Download/Anya**; em **Configurações → Escolher pasta de download**, é possível escolher outra pasta quando a TV oferece o seletor de pastas do Android.

As playlists mostram opções para ouvir tudo e baixar a playlist. A lista de playlists oferece baixar todas as playlists carregadas, com deduplicação das músicas. Uma resposta incompleta do YouTube impede iniciar o download de todas até atualizar a lista. Progresso e cancelamento continuam disponíveis; os arquivos já concluídos são mantidos ao cancelar.

## Recursos da versão 2.3

O menu ••• do player oferece velocidade, tom/pitch, reverse, timer por minutos/fim da música/fim da fila/posição exata, fila, repetição, aleatório, editor/importação SRT, fonte e cores, papel de parede, letra flutuante, vídeo com letra e exportação SRT. A ação Reverter ao adicionar à fila permanece disponível por cinco segundos, com Fechar no canto oposto.

O exportador mantém trecho ou música inteira, escolha de idioma, proporções 1:1/16:9/4:3/9:16/3:4, qualidades 240p–1080p e MP4. WebM aparece somente em Android 10+ com os codificadores exigidos. A opção **Salvar em Download/Anya** funciona sem DocumentsUI; **Escolher onde salvar** usa o seletor de arquivos do Android. Nos Androids 7–9, conceda a permissão de armazenamento antes de salvar na pasta pública.

Disponibilidade de login WebView, arquivos/fontes, microfone do controle, equalizador do sistema, sobreposição e codificadores varia com o firmware da TV. Uma TV sem seletor de documentos precisa de um gerenciador compatível com essa função para importar SRT/fontes/imagens. A busca por voz usa o serviço de reconhecimento da TV; a identificação musical precisa de um microfone que o Android disponibilize ao aplicativo.

## Otimizações e verificação

Interface horizontal própria, navegação com foco visível, margens para overscan, listas sob demanda, imagens limitadas ao tamanho de exibição, cache de imagem reduzido, ausência de desfoque/perfis animados na tela TV e compilação release com R8 e redução de recursos. A compactação do APK não altera os bytes das bibliotecas de áudio nem a qualidade das músicas.

O relatório correspondente à edição TV está em `verification/tv1`. Os relatórios `verification/2.3` pertencem à base para celular. A validação TV usa áudio silencioso e texto de diagnóstico; não utiliza músicas baixadas. Os dois modelos TCL do usuário não estavam disponíveis no ambiente de teste.

O código correspondente está em `Anya_Music_TV_2.3_Codigo_Fonte.zip`. Licença GPL-3.0 e créditos da base preservados; componentes externos mantêm suas licenças. Consulte [BUILDING_TV.md](BUILDING_TV.md) para compilar.
