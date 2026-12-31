# Tradução na edição Android TV

A edição `2.3-TV.1` usa identificação local do idioma (Google ML Kit Language Identification) e consultas opcionais HTTPS à API MyMemory/Translated. A escolha de um ou dois destinos e o ciclo original/idiomas/desativada são mantidos. A letra original e seus tempos não são substituídos no banco de dados.

O texto das consultas é enviado ao MyMemory após o usuário ativar a tradução online. O provedor tem termos e política próprios e pode registrar consultas e IP. Não enviamos áudio, arquivos de música nem credenciais/sessões do YouTube. O uso anônimo tem o limite gratuito anunciado de 5.000 caracteres/dia, pode falhar por cota ou disponibilidade e não garante traduções sem erros. Consultas repetidas e traduções concluídas são reaproveitadas em cache local limitado.

O SDK Google ML Kit Translation da edição móvel foi removido deste APK. A restrição oficial exige autorização prévia do Google para uso dessa API em televisores. Não se altera o tipo de dispositivo nem se tenta usar o tradutor móvel na TV. Os termos gerais do SDK de identificação de idioma continuam aplicáveis. A interface e os vídeos traduzidos identificam o provedor MyMemory.

Referências oficiais:

- https://developers.google.com/ml-kit/language/translation/translation-terms
- https://developers.google.com/ml-kit/terms
- https://mymemory.translated.net/doc/spec.php
- https://mymemory.translated.net/doc/usagelimits.php
- https://mymemory.translated.net/terms-and-conditions

A base mantém GPL-3.0 e os créditos originais. Os SDKs Google ML Kit/Google Play Services, a API de tradução e os demais componentes conservam seus termos próprios. Os relatórios da edição móvel em `verification/2.3` documentam a base; a edição TV tem relatório separado em `verification/tv1`.
