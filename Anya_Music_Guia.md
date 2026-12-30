# Anya Music 2.3

## Salvar vídeo com letra e baixar SRT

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

## Traduzir a letra

1. Abra **Configurações > Letra > Escolher idioma**.
2. Marque um ou dois idiomas e toque em **Salvar**. O primeiro marcado é o primeiro da alternância. **Trocar ordem** inverte os dois.
3. No player, toque no botão da letra ao lado do coração: **original → 1º idioma → 2º idioma (se escolhido) → desativada**. O próximo toque recomeça na original.
4. Ative **Tradução embaixo da original** para ver as duas juntas. Desative para ver somente a tradução nos modos de idioma. O modo original sempre permanece disponível.
5. Na primeira tradução, conecte ao Wi-Fi para baixar os modelos (cerca de 30 MB por idioma necessário). Para permitir a rede móvel, desative **Baixar idiomas somente no Wi-Fi**. Depois de baixados, os idiomas funcionam sem internet quando a letra original estiver disponível.

A tradução automática é do Google Tradutor e pode conter erros. Os tempos de cada linha são preservados. As traduções concluídas são reutilizadas de um cache local limitado a 16 MB. A letra flutuante acompanha o idioma selecionado no player. Edição manual e SRT continuam alterando apenas a letra original. Se houver falha, a letra mostra uma mensagem e o botão **Tentar novamente**.

Os arquivos desta edição estão na release 2.3 do Anya Music.


Edição pessoal do InterTune 0.13.7, com o tema da Anya. Pacote `dev.iuri.anyatune`, versão 112. Android 7.0 ou mais recente, sem root, Shizuku ou Termux.

## Instalação e atualização

Abra `Anya_Music_2.3.apk` pelo ZArchiver ou pelo gerenciador de arquivos. Autorize esse aplicativo a instalar APKs quando o Android pedir. Esta edição usa a mesma chave do Anya Music 1.0/2.0 e pode atualizá-lo mantendo os dados. Não desinstale a versão anterior para atualizar.

## Salvar em Download/Anya

No Android 10 ou mais recente, baixe uma música e aguarde a breve etapa **Salvando capa e título**. A pasta **Download/Anya** aparece com o primeiro arquivo concluído. No Android 7, 8 e 9, permita o acesso para salvar arquivos quando o app pedir, ou escolha a pasta pelo seletor do Android.

Para mudar o destino: **Configurações → Armazenamento → Pasta das músicas**. Escolha uma pasta e toque em **Usar esta pasta**. A opção **Padrão** volta a Download/Anya. Mudar o destino não move automaticamente arquivos já salvos.

O app pede a maior qualidade disponível para a conta e preserva o áudio recebido: **AAC em .m4a** ou **Opus em .opus**. A faixa não é decodificada nem recodificada para MP3. O arquivo é organizado no contêiner apropriado, com título, artistas e capa embutidos. Os pacotes comprimidos permanecem iguais aos recebidos, evitando outra compressão com perda.

Os MP3 já salvos nas versões anteriores permanecem como estão. Arquivos já concluídos não são substituídos automaticamente. Os arquivos novos ou pendentes passam a usar o formato original. O app mantém uma cópia interna para ouvir offline; apagar essa cópia não apaga o arquivo público na pasta.

## Download rápido e cancelamento

A transferência continua usando até seis conexões HTTP em paralelo quando o servidor oferece intervalos compatíveis. Sem esse suporte, o app usa a transferência sequencial. Assim que cada download termina, o arquivo é finalizado com seus metadados enquanto as seguintes músicas continuam baixando.

O painel mostra o título atual, a porcentagem e quantos áudios foram salvos. **Salvando capa e título** é uma etapa de leitura e escrita dos pacotes e metadados, sem o processamento pesado de transformar o áudio no formato original. A maior parte do progresso fica reservada ao download; o restante termina quando o arquivo está completo na pasta.

**Cancelar** interrompe os arquivos pendentes e a preparação das próximas playlists. Os arquivos já concluídos permanecem na pasta. Um arquivo que terminou no instante do cancelamento também é mantido. Arquivos incompletos são descartados. Downloads já completos dentro do app podem continuar disponíveis offline, mesmo quando sua gravação na pasta foi cancelada.

Se a gravação falhar, a cópia interna é preservada. Use **Configurações → Armazenamento → Concluir arquivos de áudio** para tentar de novo. Uma música cancelada precisa ser solicitada de novo para voltar à gravação automática.

O [Uriel Piu YT](https://github.com/irma1922rosa/uriel-piu-yt) também evita recodificar o áudio. O Anya usa M4A ou Ogg Opus para poder embutir capa e título com os mesmos pacotes de áudio. A velocidade final depende da rede, do servidor, do armazenamento e do aparelho.

## Músicas, playlists e pastas

Em **Músicas**, use as abas **Músicas**, **YouTube** e **Pastas**. Permita acesso às músicas do celular para listar as pastas.

Depois de entrar na conta, a aba **YouTube** mostra as playlists disponibilizadas pela sessão. Puxe para atualizar. O botão **Baixar playlist inteira** percorre as páginas da playlist. **Baixar TODAS as playlists** percorre as playlists do YouTube salvas na biblioteca da conta e evita baixar novamente a mesma faixa repetida em várias listas. Playlists que não carregarem são informadas; as demais continuam na fila.

O botão de microfone na pesquisa transforma sua fala em texto. O botão de identificação musical continua ao lado. A pesquisa por voz depende de um serviço de reconhecimento de fala disponível no Android.

## Opções dos três pontinhos

- **Velocidade, tom e pitch:** ajuste a velocidade, o tom em semitons e o pitch fino em cents. Desative **Vincular tom à velocidade** para ajustar o tom separadamente. **Redefinir** volta a velocidade normal e ao tom original.
- **Reverse · ativar/desativar:** prepara uma cópia temporária do áudio inteiro e começa a tocar pelo final da música. A preparação usa arquivos em disco, sem carregar a música inteira na memória. Precisa de espaço livre para o áudio descomprimido. Cancelar a preparação não modifica o arquivo original. O reverse vale para a faixa atual; ao mudar de faixa, ele é desligado.
- **Timer de suspensão:** escolha minutos, um horário, fim da música/vídeo, fim do álbum ou fim da playlist/fila. **Parar em um minuto exato da música** aceita `2:30` ou `1:02:30`. A posição precisa estar depois do ponto atual. Esse modo acompanha pausas, velocidade e buscas; mudar de faixa cancela o timer de posição. O fim da playlist corresponde ao fim da fila atual.
- **Letra flutuante · ligar/desligar:** na primeira vez, ative **Permitir exibir sobre outros apps** na tela do Android e volte ao Anya. Arraste pelo cabeçalho para mover a janela e use **×** para fechá-la. Letras sincronizadas acompanham o áudio; letras sem sincronização podem ser roladas. A notificação também tem **Fechar**.
- **Editar letra / importar SRT:** escreva texto simples, LRC ou importe um arquivo `.srt`. Confira e toque em **Salvar**. SRT aceita UTF-8 ou UTF-16, mantém início e fim dos trechos e é sincronizado com a música. Limite de importação: 2 MB.
- **Cores, fundo e fonte da letra:** escolha a cor da letra e do fundo, ligue/desligue o fundo e escolha um papel de parede. As cores aceitam `#RRGGBB` ou `#AARRGGBB`, com transparência nos dois primeiros dígitos. O papel de parede é ajustado para limitar o uso de memória. Fontes TTF, OTF e TTC, ou outros formatos que o Android consiga abrir, podem ser importadas. O mesmo estilo vale para a janela flutuante.

O botão para mostrar/ocultar a letra continua ao lado do coração.

## Reverter uma adição à fila

Ao usar **Tocar a seguir** ou **Adicionar à fila**, o aviso aparece por **5 segundos**. **Reverter** fica à direita e **×** à esquerda. A reversão identifica as cópias recém-adicionadas, preservando outras cópias da mesma música que já estavam na fila.

## Verificação e código

Os resultados da compilação, testes e verificação de assinatura acompanham o código-fonte público. Nesta edição, MP4 e SRT também foram verificados no Android 7 emulado; veja verification/2.3. Os testes usam bytes aleatórios e sinais de diagnóstico, sem baixar músicas de terceiros. O funcionamento no aparelho, na conta real e sobre outros apps precisa ser conferido no Android; os testes de computador não substituem essa verificação.

Use `Anya_Music_2.3_Codigo_Fonte.zip` para publicar o código: esse pacote não contém a chave de assinatura. A chave original é guardada separadamente e não acompanha o código público. Mantenha `signing/` e `keystore.properties` privados; eles estão no `.gitignore`. O app mantém a licença GPL-3.0 e os créditos originais; o LAME mantém sua licença LGPL e seu código acompanha o projeto.

## Se a aba Pastas estiver vazia

Abra **Pastas > Busca local** e confira **Ativar mídia local**. Em **Configurar locais de busca… > Adicionar uma nova pasta**, escolha as pastas com suas músicas e confirme. Toque em **Buscar**. Se o Android pedir acesso a músicas e áudio, permita e toque no botão de busca novamente. Aguarde a conclusão e volte à aba Pastas.

