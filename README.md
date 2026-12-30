# Anya Music 2.1

Player para Android com tema da Anya, baseado no [InterTune 0.13.7](https://github.com/ItzSkyeYT/InterTune/tree/v0.13.7).

**[Baixar o APK 2.1](https://github.com/irma1922rosa/anya-music/releases/download/v2.1/Anya_Music_2.1.apk)** · [Release e arquivos](https://github.com/irma1922rosa/anya-music/releases/tag/v2.1) · [Código-fonte completo](https://github.com/irma1922rosa/anya-music/releases/download/v2.1/Anya_Music_Codigo_Fonte.zip)

## Novidade da versão 2.1

Os downloads preservam o áudio original: **AAC em M4A** ou **Opus em .opus**, com **capa, título e artista incorporados**. A finalização organiza o contêiner e grava os metadados sem recodificar o áudio para MP3. Isso elimina a conversão automática e preserva os pacotes de áudio recebidos. A velocidade final depende da rede e do armazenamento do aparelho.

Os MP3 já salvos continuam disponíveis. O APK mantém a assinatura das versões anteriores do Anya Music.

## Recursos

- Pasta padrão `Download/Anya`, com opção de escolher outra pasta nas configurações.
- Downloads com até seis intervalos HTTP em paralelo quando o servidor permite; alternativa sequencial automática.
- Playlists do YouTube da conta, download de uma playlist ou de todas, progresso em porcentagem, nome da faixa e cancelamento que preserva os arquivos concluídos.
- Músicas, playlists do YouTube e pastas do celular; pesquisa por voz.
- Botão de letra ao lado do coração; letras flutuantes sobre outros apps.
- Edição manual e importação SRT; fonte personalizada, cores, fundo e papel de parede.
- Velocidade, tom, pitch, reprodução ao contrário e timer no menu de três pontinhos.
- Desfazer a adição à fila por cinco segundos.

## Instalação

Requer **Android 7.0 ou superior**. O APK inclui ARM64, ARMv7, x86 e x86_64. Baixe `Anya_Music_2.1.apk` na release e instale por cima da versão anterior para atualizar.

A primeira gravação em uma pasta escolhida exige conceder acesso pelo seletor de pastas do Android. Consulte o [guia de uso](Anya_Music_Guia.md).

## Código e compilação

O projeto completo está no anexo **`Anya_Music_Codigo_Fonte.zip` da release**. Os arquivos automáticos “Source code (zip/tar.gz)” do GitHub contêm somente este repositório de distribuição.

O código público não contém a chave privada de assinatura. Para compilar com sua própria chave, consulte [BUILDING.md](BUILDING.md). O ZIP inclui as alterações, dependências nativas e relatórios correspondentes ao APK.

## Verificação

- 163 testes automatizados aprovados, sem falhas, erros ou testes ignorados.
- Validação com sinais de diagnóstico: pacotes AAC/Opus preservados, capa e tags presentes, decodificação conferida com ffprobe/ffmpeg.
- Assinaturas v1/v2/v3 e alinhamento de 16 KiB verificados.
- O ambiente de compilação não realizou teste no aparelho nem download real do YouTube. Os relatórios estão em `verification` no código-fonte.

SHA-256 do APK:

```text
a261cd37bdffa26a90f2b6f13423f3623b235b7b9b496112c8dc88ecb6697172
```

## Licença e créditos

Código sob [GPL-3.0](LICENSE), preservando os créditos do InterTune e dos projetos de origem. A biblioteca opcional LAME mantém a licença LGPL-2.1-ou-posterior; suas fontes e avisos acompanham o ZIP. O Anya Music é um projeto independente.
