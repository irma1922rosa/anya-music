# Anya Music 2.3

Player para Android com tema da Anya, baseado no [InterTune 0.13.7](https://github.com/ItzSkyeYT/InterTune/tree/v0.13.7).

**[Baixar o APK 2.3](https://github.com/irma1922rosa/anya-music/releases/download/v2.3/Anya_Music_2.3.apk)** · [Release e arquivos](https://github.com/irma1922rosa/anya-music/releases/tag/v2.3) · [Código-fonte completo](https://github.com/irma1922rosa/anya-music/releases/download/v2.3/Anya_Music_2.3_Codigo_Fonte.zip)

## Android TV · 2.3-TV.1

**[Baixar o APK para Android TV](https://github.com/irma1922rosa/anya-music/releases/download/v2.3-tv.1/Anya_Music_TV_2.3.apk)** · [Release TV](https://github.com/irma1922rosa/anya-music/releases/tag/v2.3-tv.1) · [Código-fonte TV](https://github.com/irma1922rosa/anya-music/releases/download/v2.3-tv.1/Anya_Music_TV_2.3_Codigo_Fonte.zip)

Edição para **Android TV / Google TV 7.0 ou superior**, com interface horizontal, controle remoto, foco visível e ARMv7/ARM64/x86/x86_64 no mesmo APK (17,6 MB). Inclui os recursos da base 2.3, como reverse, timer, letras, exportação de vídeo e SRT, playlists, downloads e pastas/USB.

A tradução TV usa **MyMemory online**, opcional, com limite gratuito anunciado de **5.000 caracteres por dia** e cache local. A identificação de idioma roda no aparelho. Pacote `dev.iuri.anyatune.tv`, versão `2.3-TV.1`, código 113, com biblioteca e sessão próprias.

**14 verificações aprovadas em Android TV 7 emulado**, incluindo áudio em 48 kHz, controle remoto, reverse, timer, letras, SRT e MP4 com áudio. As TVs físicas TCL não estavam disponíveis para teste. Consulte o [guia TV](Anya_Music_TV_Guia.md), [compilação TV](BUILDING_TV.md), [avisos da tradução TV](TRANSLATION_NOTICES_TV.md) e [hashes TV](SHA256SUMS_TV.txt).

## Novidades da versão 2.3

No menu dos três pontinhos do player:

- **Salvar vídeo com letra:** escolha o idioma, a proporção da tela e a qualidade antes de salvar.
- **Trecho ou música inteira:** informe início e fim em segundos, `mm:ss` ou `hh:mm:ss`; também aceita vírgula decimal.
- **Proporções:** quadrado 1:1, horizontal 16:9 ou 4:3, vertical 9:16 ou 3:4.
- **Qualidades:** 240p, 360p, 480p, 720p e 1080p, a 30 fps. O lado menor define a qualidade: 720p vertical é 720×1280, horizontal é 1280×720.
- **Formatos:** MP4 (H.264/AAC) ou WebM (VP8/Opus). WebM aparece em Android 10+ quando o aparelho oferece os codificadores necessários.
- O vídeo usa título, artista, fonte, cores e fundo/capa ou papel de parede da letra. A exportação usa o áudio no tempo original.
- **Baixar letra .srt:** exporte a letra original ou traduzida em UTF-8, com os tempos de cada linha; a original pode ficar junto da tradução.
- Escolha a pasta no seletor de arquivos do Android. Há progresso e cancelamento na tela e na notificação.
- Letras sem sincronização exigem importar um SRT ou aceitar explicitamente tempos aproximados.

## Tradução de letras

Em **Configurações > Letra > Escolher idioma**, selecione um ou dois idiomas na ordem desejada:

- **Um idioma:** letra desligada → original → idioma escolhido → desligada.
- **Dois idiomas:** letra desligada → original → primeiro idioma → segundo idioma → desligada.
- **Tradução embaixo da original** ligada mostra as duas juntas nos modos traduzidos; desligada mostra somente a tradução. O modo original permanece disponível.
- A letra flutuante acompanha o idioma escolhido. A letra original, os arquivos SRT e os tempos de cada linha são preservados.
- Tradução automática do Google Tradutor no aparelho. Os modelos são baixados no primeiro uso, com Wi-Fi por padrão e opção de permitir dados móveis. Depois, funcionam sem internet quando a letra original está disponível.
- As traduções concluídas são guardadas em um cache local limitado a 16 MB.
- APK universal com bibliotecas nativas comprimidas, mantendo ARM64, ARMv7, x86 e x86_64. A compressão reduz o instalador sem alterar os binários ou a qualidade do áudio.

A tradução está disponível em celulares e tablets. Consulte [funcionamento e avisos](TRANSLATION_NOTICES.md).

## Downloads no formato original

Os downloads preservam o áudio original: **AAC em M4A** ou **Opus em .opus**, com **capa, título e artista incorporados**. A finalização organiza o contêiner e grava os metadados sem recodificar o áudio para MP3. Isso elimina a conversão automática e preserva os pacotes de áudio recebidos. A velocidade final depende da rede e do armazenamento do aparelho.

Os MP3 já salvos continuam disponíveis. O APK mantém a assinatura das versões anteriores do Anya Music.

## Recursos

- Exportação de vídeo com letra e de legenda SRT pelo menu do player.
- Pasta padrão `Download/Anya`, com opção de escolher outra pasta nas configurações.
- Downloads com até seis intervalos HTTP em paralelo quando o servidor permite; alternativa sequencial automática.
- Playlists do YouTube da conta, download de uma playlist ou de todas, progresso em porcentagem, nome da faixa e cancelamento que preserva os arquivos concluídos.
- Músicas, playlists do YouTube e pastas do celular; pesquisa por voz.
- Botão de letra ao lado do coração; letras flutuantes sobre outros apps.
- Edição manual e importação SRT; fonte personalizada, cores, fundo e papel de parede.
- Velocidade, tom, pitch, reprodução ao contrário e timer no menu de três pontinhos.
- Desfazer a adição à fila por cinco segundos.

## Instalação

Requer **Android 7.0 ou superior**. O APK inclui ARM64, ARMv7, x86 e x86_64. Baixe `Anya_Music_2.3.apk` na release e instale por cima da versão anterior para atualizar.

A primeira gravação em uma pasta escolhida exige conceder acesso pelo seletor de pastas do Android. Consulte o [guia de uso](Anya_Music_Guia.md).

## Código e compilação

O projeto completo está no anexo **`Anya_Music_2.3_Codigo_Fonte.zip` da release**. Os arquivos automáticos “Source code (zip/tar.gz)” do GitHub contêm somente este repositório de distribuição.

O código público não contém a chave privada de assinatura. Para compilar com sua própria chave, consulte [BUILDING.md](BUILDING.md). O ZIP inclui as alterações, dependências nativas e relatórios correspondentes ao APK.

## Verificação

- **74 testes unitários aprovados**, incluindo 33 novos testes de recorte, tempos, idiomas, legendas e dimensões, sem falhas, erros ou testes ignorados.
- APK instalado em **Android 7.0 emulado**. A instrumentação gerou MP4 horizontal 360p, vertical 720p, quadrado 1080p e música inteira 240p, conferindo áudio, imagem, resolução e duração.
- O serviço gravou SRT UTF-8 com os tempos esperados. Os quatro vídeos foram analisados com ffprobe e decodificados com ffmpeg.
- WebM não estava disponível no Android 7 utilizado; a execução em Android 10+ ainda precisa de conferência. A opção depende dos codificadores do aparelho.
- Os testes de tradução usam backend simulado. Não foram baixadas músicas nem executados modelos reais de tradução nesta validação.
- Assinaturas v1/v2/v3 e alinhamento de 16 KiB verificados; as 32 bibliotecas nativas foram conferidas byte a byte contra as entradas da compilação.
- Relatórios atuais em `verification/2.3` no código-fonte; os relatórios anteriores registram suas respectivas versões.

SHA-256 do APK:

```text
39849cce79b6ce0efb9c29ac7d40286285dfd3da438aadd47513aa7b74ef5ebe
```

## Licença e créditos

A base mantém a licença [GPL-3.0](LICENSE) e os créditos do InterTune e dos projetos de origem. A biblioteca opcional LAME mantém a licença LGPL-2.1-ou-posterior; suas fontes e avisos acompanham o ZIP. A tradução usa Google ML Kit e Google Play Services, que têm termos próprios; consulte [os avisos de tradução](TRANSLATION_NOTICES.md). O Anya Music é um projeto independente.


