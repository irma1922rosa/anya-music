# Anya Music 2.2

Player para Android com tema da Anya, baseado no [InterTune 0.13.7](https://github.com/ItzSkyeYT/InterTune/tree/v0.13.7).

**[Baixar o APK 2.2](https://github.com/irma1922rosa/anya-music/releases/download/v2.2/Anya_Music_2.2.apk)** · [Release e arquivos](https://github.com/irma1922rosa/anya-music/releases/tag/v2.2) · [Código-fonte completo](https://github.com/irma1922rosa/anya-music/releases/download/v2.2/Anya_Music_2.2_Codigo_Fonte.zip)

## Novidades da versão 2.2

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

- Pasta padrão `Download/Anya`, com opção de escolher outra pasta nas configurações.
- Downloads com até seis intervalos HTTP em paralelo quando o servidor permite; alternativa sequencial automática.
- Playlists do YouTube da conta, download de uma playlist ou de todas, progresso em porcentagem, nome da faixa e cancelamento que preserva os arquivos concluídos.
- Músicas, playlists do YouTube e pastas do celular; pesquisa por voz.
- Botão de letra ao lado do coração; letras flutuantes sobre outros apps.
- Edição manual e importação SRT; fonte personalizada, cores, fundo e papel de parede.
- Velocidade, tom, pitch, reprodução ao contrário e timer no menu de três pontinhos.
- Desfazer a adição à fila por cinco segundos.

## Instalação

Requer **Android 7.0 ou superior**. O APK inclui ARM64, ARMv7, x86 e x86_64. Baixe `Anya_Music_2.2.apk` na release e instale por cima da versão anterior para atualizar.

A primeira gravação em uma pasta escolhida exige conceder acesso pelo seletor de pastas do Android. Consulte o [guia de uso](Anya_Music_Guia.md).

## Código e compilação

O projeto completo está no anexo **`Anya_Music_2.2_Codigo_Fonte.zip` da release**. Os arquivos automáticos “Source code (zip/tar.gz)” do GitHub contêm somente este repositório de distribuição.

O código público não contém a chave privada de assinatura. Para compilar com sua própria chave, consulte [BUILDING.md](BUILDING.md). O ZIP inclui as alterações, dependências nativas e relatórios correspondentes ao APK.

## Verificação

- 108 testes automatizados aprovados, incluindo 19 novos testes da alternância, cancelamento e exibição das traduções, sem falhas, erros ou testes ignorados.
- Os testes de tradução usam um backend simulado; a execução dos modelos no celular não foi verificada no ambiente de compilação.
- Validação com sinais de diagnóstico: pacotes AAC/Opus preservados, capa e tags presentes, decodificação conferida com ffprobe/ffmpeg.
- Assinaturas v1/v2/v3 e alinhamento de 16 KiB verificados.
- O ambiente de compilação não realizou teste no aparelho nem download real do YouTube. Os relatórios da 2.2 estão em `verification/2.2` no código-fonte; os demais registram a compilação anterior.

SHA-256 do APK:

```text
b051e56fbe09be974631172766e0d86f24461e425034e468e63b46232168615c
```

## Licença e créditos

A base mantém a licença [GPL-3.0](LICENSE) e os créditos do InterTune e dos projetos de origem. A biblioteca opcional LAME mantém a licença LGPL-2.1-ou-posterior; suas fontes e avisos acompanham o ZIP. A tradução usa Google ML Kit e Google Play Services, que têm termos próprios; consulte [os avisos de tradução](TRANSLATION_NOTICES.md). O Anya Music é um projeto independente.

