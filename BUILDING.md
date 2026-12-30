# Anya Music 2.3

Edição pessoal baseada no InterTune 0.13.7, revisão base `8b4bf34878aba334acaa972bbf8c1d5839e4a06b` (confira o histórico original da base). As mudanças de interface, download e recursos pessoais ficam principalmente em `app/src/main/java/com/dd3boh/outertune/anya`, com integrações no player, fila, letras, pesquisa e biblioteca.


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

## Tradução da letra

Em **Configurações > Letra > Escolher idioma**, selecione um ou dois idiomas. A ordem escolhida define o ciclo do botão da letra ao lado do coração:

- Um idioma: desativada → original → primeiro idioma → desativada.
- Dois idiomas: desativada → original → primeiro idioma → segundo idioma → desativada.

**Tradução embaixo da original** ligada mostra as duas nos modos traduzidos; desligada mostra somente a tradução. O modo original sempre mostra a letra original.

A tradução e a identificação do idioma usam Google ML Kit no aparelho, com modelos baixados no primeiro uso. O padrão exige Wi-Fi, com opção de usar dados móveis. Não é necessária uma chave de API. As linhas, tempos e letra original são preservados; a ordem das palavras traduzidas não reutiliza tempos de palavras da original. A letra flutuante segue o idioma escolhido. Um cache privado por conteúdo evita traduzir novamente a mesma letra.

Os SDKs Google têm termos próprios; veja `TRANSLATION_NOTICES.md` e a lista de bibliotecas no aplicativo. Esta edição integra os arquivos da release 2.3. Os relatórios antigos em `verification` correspondem à versão 2.1; os novos ficam em `verification/2.3`.

## Compilar o APK

Requisitos: JDK 21, Android SDK 36 e build-tools 35.0.0. Configure `sdk.dir` em `local.properties` ou escolha o SDK no Android Studio.

```sh
chmod +x gradlew
./gradlew :app:assembleCoreUserdebug --no-configuration-cache
```

O resultado fica em `app/build/outputs/apk/core/userdebug`. O APK distribuído foi assinado novamente com a mesma chave via apksigner 35.0.0, habilitando as assinaturas v1, v2 e v3; assinatura e alinhamento de 16 KiB foram conferidos depois. A variante `coreUserdebug` usa `DEBUG=false` e `PREVIEW_FEATURES=false`, mantendo o comportamento de produção. O APK inclui ARM64, ARMv7, x86 e x86_64 e exige Android 7.0 ou mais recente.

O pacote público de fontes exclui a chave privada e os arquivos de assinatura. Para compilar com sua própria chave, crie o seu keystore.properties local. Para futuras atualizações de uma instalação, mantenha a mesma chave e o pacote dev.iuri.anyatune, aumentando o versionCode.

O R8/D8 está fixado em 8.13.19 para os metadados Kotlin das dependências. O código usa as bibliotecas nativas TagLib já incluídas em `taglib/src/main/jniLibs`, sem precisar de NDK para a compilação normal desta variante.

## Downloads sem recodificação

Os downloads usam `DownloadFormat.ORIGINAL`: o AAC é remuxado para M4A, e o Opus para Ogg Opus. `SongFiles` passa os pacotes recebidos diretamente para `M4aWriter` ou `OggOpusWriter`, com as tags e a capa, sem decodificar PCM nem executar codificadores. A pasta pública recebe a extensão e o MIME correspondentes ao arquivo. A pasta escolhida nas configurações usa o mesmo caminho sem recodificação.

Os MP3 já salvos permanecem registrados. A preferência interna de arquivos públicos mantém sua chave antiga para preservar esses registros. Os recursos da edição 2.0 permanecem.

Os codificadores Java e nativo de MP3 continuam disponíveis para exportações explícitas em outro formato. Eles não são usados nos downloads automáticos desta edição. O código LGPL do LAME e seus quatro binários continuam incluídos para essa função opcional.

## Novos fluxos

- Até seis transferências HTTP de intervalos em paralelo, com validação de Content-Range, tamanho e ETag; recuo para o leitor sequencial quando o servidor não oferece intervalos compatíveis. O leitor normal do Media3 continua sendo o único escritor do cache.
- Finalização de cada faixa com título e capa ao terminar o download; progresso separado de rede/gravação, cancelamento e preservação dos arquivos concluídos.
- Download de uma playlist ou de todas as playlists do YouTube da biblioteca, com deduplicação por faixa e preparação cancelável. A adição à fila de downloads ocorre em grupos para manter a interface responsiva.
- Reverse em disco com PCM de 16 bits, invertendo quadros completos para preservar os canais; arquivos originais não são alterados.
- Timer existente ampliado para parar em uma posição exata da faixa, acompanhando pausas, buscas e velocidade.
- Serviço de letra flutuante ativado pelo usuário, com permissão de sobreposição, notificação para fechar, rolagem e estilo compartilhado com o player.
- Edição de letra com importação de SRT, cores, fundo, papel de parede e arquivo de fonte.
- Pesquisa por voz, pastas dentro de Músicas e reversão de adições à fila por cinco segundos. Um identificador de inserção sobrevive às cópias e à ordenação aleatória da fila, preservando cópias anteriores da mesma música.

## Verificação

```sh
./gradlew :app:testCoreUserdebugUnitTest \
  --tests 'com.dd3boh.outertune.anya.*' \
  --tests 'com.dd3boh.outertune.playback.AnyaPositionTimerTest' \
  --tests 'com.dd3boh.outertune.playback.downloadManager.DownloadFormatsTest' \
  --tests 'com.dd3boh.outertune.playback.downloadManager.FileEncodersTest' \
  --tests 'com.dd3boh.outertune.playback.downloadManager.SongFilesConversionTest' \
  --tests 'com.dd3boh.outertune.playback.SleepTimerEndsTest' \
  --tests 'com.dd3boh.outertune.playback.SleepTimerRulesTest' \
  --tests 'com.dd3boh.outertune.playback.SleepTimerSongEndTest' \
  --tests 'com.dd3boh.outertune.playback.SleepClockTimeTest' \
  --tests 'com.dd3boh.outertune.playback.QueueBoardAddSongsTest' \
  --tests 'com.dd3boh.outertune.playback.QueueBoardRemoveSongTest'
```

Para os testes adicionais de preservação de pacotes, gere os sinais de diagnóstico com `python3 verification/create-original-fixtures.py` e execute `AnyaOriginalContainerTest`. O teste compara os pacotes AAC e Opus antes e depois da gravação dos metadados. A validação externa com ffprobe/ffmpeg também compara os hashes dos pacotes e confere título, artista, capa e decodificação.

Os testes de transferência usam bytes aleatórios e um servidor simulado. Os testes de codecs usam somente sinais de diagnóstico. As amostras musicais de testes da base e do LAME não acompanham esta cópia. `AnyaMp3BenchmarkTest` compara os codificadores apenas quando uma biblioteca JNI para o computador está disponível; ele é ignorado nos outros ambientes. Os testes normais de MP3 verificam também a implementação Java.

Os resultados JUnit, assinatura, requisitos do APK e medições do computador ficam em `verification`. O benchmark de computador não mede o Moto G24, a rede ou o YouTube. Login real, permissões do aparelho, reprodução, reverse e sobreposição precisam de conferência no Android.

O guia de uso fica em `Anya_Music_Guia.md`. O app mantém a licença GPL-3.0 e os créditos originais. O LAME mantém a licença LGPL-2.1-ou-posterior; veja `native/NOTICE.md` e `native/lame-3.100/COPYING`.

## Verificação da edição 2.3

74 testes unitários aprovados, incluindo 33 novos. MP4 em quatro combinações de proporção/resolução e SRT pelo serviço foram verificados no Android 7 emulado; os vídeos também passaram por ffprobe e ffmpeg. WebM e modelos reais de tradução não foram executados nesse ambiente. Veja verification/2.3 para o escopo e os resultados.

O teste Android está em app/src/androidTest/java/com/dd3boh/outertune/anya/AnyaExportRuntimeChecks.kt e usa apenas silêncio e frases de diagnóstico.

