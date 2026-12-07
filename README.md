# Omlet Reborn — projeto Android + servidor de salas

Projeto-fonte para Android (Kotlin) com gravação local de tela em MP4, salvamento em `Movies/OmletReborn`, controles flutuantes de pausa/retomada/encerramento e chamadas de voz WebRTC entre duas pessoas usando salas por código.

> **Importante:** este é o código-fonte, não um APK já compilado. A chamada precisa do servidor de sinalização incluído em `signaling-server`. O projeto não foi compilado nem testado neste ambiente. É necessário compilar e testar em aparelhos reais antes de distribuir.

## O que está implementado
- Interface Android com entrada de endereço do servidor, código da sala e apelido.
- Chamada de voz WebRTC 1:1; botão para silenciar/reativar o microfone da chamada.
- Servidor WebSocket incluído, com salas limitadas a duas pessoas.
- Gravação de tela MP4 com áudio do microfone do aparelho (MediaProjection + MediaRecorder).
- Bolinha flutuante para pausar/retomar somente a gravação e encerrar o vídeo.
- Vídeos gravados em `Movies/OmletReborn`.

## Limitações reais (não ocultar)
- **Não há contas, lista de amigos, notificações ou chat de texto** nesta versão. O convite é compartilhar o mesmo código da sala.
- O áudio gravado é o microfone capturado pelo MediaRecorder. O Android pode impedir captura simultânea do microfone por dois serviços/app de voz em determinados aparelhos; nesse caso a chamada pode funcionar, mas a faixa de áudio do vídeo pode ficar sem som ou com comportamento diferente. Não existe garantia de gravar o áudio interno de Roblox/outros apps.
- O botão de mute da chamada controla a faixa de microfone WebRTC. A gravação usa a entrada MIC do Android e não possui um mute de gravação independente nesta implementação.
- Para chamadas fora da mesma rede, o servidor precisa ser publicado com endereço **WSS** (TLS). STUN está configurado; algumas redes/NAT exigem TURN, que não está incluso e pode ser necessário.
- O Samsung Galaxy A03s tem recursos limitados; reduza a qualidade se houver travamentos. A captura de tela depende da permissão MediaProjection e de restrições do Android/fabricante.

## 1. Configurar o servidor de chamada
É necessário um computador ou serviço de hospedagem Node.js para manter o servidor online. Na pasta `signaling-server`:

```bash
npm install
npm start
```

O servidor inicia na porta 8787. Para testar dois aparelhos na mesma rede Wi-Fi, use no app `ws://IP_LOCAL_DO_COMPUTADOR:8787`. Para usar pela internet, publique o Node server em um serviço com TLS e informe no app o endereço `wss://seu-dominio`. Não exponha `ws://` aberto na internet.

## 2. Compilar o APK
1. Instale Android Studio (versão atual) e Android SDK Platform 35.
2. Abra a pasta `OmletReborn` no Android Studio.
3. Aguarde a sincronização do Gradle e a resolução das dependências.
4. Em **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. O APK de depuração, se a compilação terminar sem erros, ficará em `app/build/outputs/apk/debug/app-debug.apk`.

Também é possível compilar em ambiente com JDK 17 e Gradle 8.9+ usando `gradle assembleDebug`.

## 3. Usar
1. Inicie o servidor de sinalização.
2. Nos dois celulares, instale o APK.
3. Conceda permissão de microfone.
4. Digite o mesmo endereço do servidor e o mesmo código de sala nos dois aparelhos, com apelidos diferentes.
5. Toque em **Entrar na chamada**.
6. Para gravar, toque em **Começar gravação** e aceite a captura de tela do Android.
7. Ative a permissão **Aparecer sobre outros apps** para usar a bolinha flutuante.

## Requisitos
- Android 8.0+ (minSdk 26); recomendado Android 10+.
- Internet para chamadas WebRTC e permissão de microfone.
- Android Studio / JDK 17 para compilar.

## Segurança e privacidade
O servidor de sinalização encaminha apenas mensagens de conexão WebRTC; a mídia de voz é transmitida diretamente entre os aparelhos via WebRTC quando a rede permite. O servidor não tem autenticação, criptografia de sala própria ou moderação: use códigos difíceis de adivinhar e não publique o servidor sem TLS e controles adicionais.
