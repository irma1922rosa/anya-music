# Compilar a edição TV

Requisitos: JDK 21 completo, Android SDK com plataforma 36 e build-tools 35.0.0. O wrapper usa Gradle 9.1.0. A variante `core` reutiliza as bibliotecas nativas fornecidas no projeto e não precisa de NDK.

1. Extraia o ZIP e entre em `Anya_Music`.
2. Configure `ANDROID_HOME`, ou crie `local.properties` com `sdk.dir=/caminho/do/android-sdk`.
3. Compile o código e depois gere o APK com os comandos abaixo, sem editar os fontes entre as duas etapas.
4. O APK está em `app/build/outputs/apk/core/release/`.

```sh
./gradlew --no-daemon --max-workers=1 \
  '-Dorg.gradle.jvmargs=-Xmx1536M -XX:MaxMetaspaceSize=768m -Dkotlin.daemon.jvm.options=-Xmx3072M' \
  :app:compileCoreReleaseKotlin :app:compileCoreReleaseJavaWithJavac

./gradlew --no-daemon --max-workers=1 \
  '-Dorg.gradle.jvmargs=-Xmx5120M -XX:MaxMetaspaceSize=768m' \
  -x :app:kspCoreReleaseKotlin -x :app:compileCoreReleaseKotlin \
  :app:assembleCoreRelease
```

O build release otimizado tem um grafo de código grande. Separar as etapas reduz o pico de memória numa máquina com aproximadamente 10 GB de RAM. Mantenha o emulador e outros programas pesados fechados durante a otimização R8. Só pule KSP/Kotlin depois de a primeira etapa terminar com sucesso e sem alterações nos fontes ou dependências; caso contrário, execute a primeira etapa novamente. O heap configurado é das ferramentas e não aumenta o consumo de memória do aplicativo na TV.

Sem `keystore.properties`, o build público gera APK sem assinatura. Assine-o com sua própria chave. A chave privada da distribuição não faz parte do código público. APKs assinados com outra chave não atualizam instalações assinadas pela distribuição.

Versão: `2.3-TV.1`; código 113; applicationId `dev.iuri.anyatune.tv`; Android mínimo 24, alvo 36. A variante release usa R8 e redução de recursos. `jniLibs.useLegacyPackaging=true` compacta os arquivos nativos no APK; os dados das bibliotecas são preservados e o instalador extrai somente a arquitetura do aparelho.

## Verificação

Testes selecionados:

```sh
./gradlew --no-daemon --max-workers=2 :app:testCoreReleaseUnitTest \
  --tests 'com.dd3boh.outertune.tv.TvRulesTest' \
  --tests 'com.dd3boh.outertune.anya.*' \
  --tests 'com.dd3boh.outertune.lyrics.LyricsVideoPlanTest'
```

Instrumentação: `./gradlew :app:assembleCoreReleaseAndroidTest`. Nesta revisão os dois fontes de instrumentação não usam processamento de anotações; em máquinas com pouca memória, pode-se adicionar `-x :app:kspCoreReleaseAndroidTestKotlin`. O runner é `com.dd3boh.outertune.tv.AnyaTvRuntimeChecks`; APK e APK de teste precisam estar assinados com o mesmo certificado. Ele se destina a um emulador/dispositivo de teste Android TV, cria áudio silencioso e texto de diagnóstico e grava os resultados em `files/verification-tv`. Conceda as permissões de leitura/gravação de armazenamento no Android 7–9 para o teste de exportação pública. O APK de teste não faz parte da distribuição.

Antes de assinar o APK de teste, execute `python3 tools/tv/strip_test_desugar.py entrada-androidTest.apk teste-sem-runtime-duplicado.apk` e assine a saída. O AGP inclui no teste uma cópia parcial de `j$`; seu carregador pode sobrepor a cópia completa do aplicativo no Android 7. O helper só remove DEX compostos exclusivamente por essas classes e preserva o código do teste. O APK de produção permanece intacto.

## Estrutura TV

`app/src/main/java/com/dd3boh/outertune/tv` contém atividade, telas, foco, controles do controle remoto, leitura do MediaStore e o provedor online de tradução. Os serviços de reprodução, downloads, reverse, legendas e exportação da versão 2.3 são compartilhados. `MainActivity` encaminha as entradas de notificação/links para a atividade TV.

A edição TV não depende de ML Kit Translation. A identificação de idioma usa ML Kit Language Identification; as traduções são consultas opcionais HTTPS ao MyMemory. O aplicativo nunca envia credenciais do YouTube a esse provedor. Termos e funcionamento estão em `TRANSLATION_NOTICES_TV.md`.

Na validação sem KVM, o emulador oficial Android TV 7.0 x86 precisou de `-qemu -cpu max`: o modelo de CPU padrão não expunha uma instrução usada pelo codificador H.264 do sistema. Esse ajuste pertence ao ambiente de teste e não modifica o APK. O relatório final inclui os 14 checks e o MP4 exportado.
