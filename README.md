# Operação Aprovação — Android
Projeto pessoal, não oficial. Preserva o HTML e as duas artes incorporadas, adaptando o layout à horizontal. Sem permissão de internet; tela ligada e modo imersivo enquanto a Activity estiver ativa.

## Compilar
Abra esta pasta no Android Studio, com JDK 17, Gradle 8.9 e Android SDK 35. Sincronize e use Build > Build APK(s). O APK debug fica em app/build/outputs/apk/debug/app-debug.apk.
Alternativamente, envie todos os arquivos (incluindo .github) a um repositório GitHub e execute Actions > Compilar APK; baixe o artefato PCMG-APK e extraia o APK. Instale no telefone autorizando a instalação dessa fonte. Android 6 ou superior. Não foi compilado nem testado em aparelho neste ambiente.

## Trocar o ícone do Android
Substitua apenas `app/src/main/res/drawable-nodpi/icone_app.png` por sua imagem PNG quadrada (idealmente 512 × 512 ou 1024 × 1024, brasão centralizado, fundo transparente). Mantenha exatamente esse nome. O Android ajusta a imagem à densidade e aplica o ícone adaptativo nas versões 8 ou superiores. O ícone inicial é um cronômetro provisório. O commit na branch main dispara a compilação e publicação no GitHub Releases. O aplicativo é de estudos, não oficial.
