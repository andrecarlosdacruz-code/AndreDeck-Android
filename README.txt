# André Deck para Android 2.3.6

Este projeto gera um APK simples que abre o painel do PC em WebView, em tela cheia,
e mantém a tela ligada.

## Antes de compilar
- O celular e o PC precisam estar na mesma rede Wi-Fi.
- O servidor André Deck precisa estar rodando no PC.
- O endereço configurado é `http://192.168.0.5:8765`.
- Se o IP do PC mudar, altere `PANEL_URL` em `MainActivity.java`.

## Gerar APK sem instalar ferramentas no PC
1. Crie um repositório GitHub vazio chamado `AndreDeck-Android`.
2. Envie todos os arquivos desta pasta para a branch `main`.
3. Abra a aba **Actions** do repositório.
4. Se solicitado, permita executar workflows.
5. Abra **Build Andre Deck APK** e aguarde terminar.
6. Na execução concluída, baixe o artefato **AndreDeck-APK**.
7. Extraia o ZIP e instale `app-debug.apk` no Galaxy Y.

## Compatibilidade
O projeto usa minSdkVersion 10 (Android 2.3.3) e APIs antigas de tela cheia.
A compilação online ainda precisa ser executada para confirmar o APK final.


Build workflow updated to install Android SDK command-line tools directly and use Gradle 7.6.4.
