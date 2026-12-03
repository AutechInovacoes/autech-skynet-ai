# Inteligência Fantasma — Matrix AI // AUTECH

Assistente neural web em `index.html`: núcleo neural sináptico reativo, chuva digital Matrix, ativação por voz ("Autech"), pesquisa global em tempo real, Terminal de Pesquisa Neural e Mundo Virtual Holográfico.

## 1) Subir para o GitHub

Pré-requisitos: Git e uma conta no GitHub.

```bash
git init
git add .
git commit -m "Inteligência Fantasma Matrix AI — primeira versão"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
git push -u origin main
```

Alternativa sem instalar Git (recomendado para iniciantes):
1. Acesse `https://github.com/new` e crie um repositório vazio.
2. Clique em "uploading an existing file" e envie `index.html`, `manifest.webmanifest`, `icon.svg`, `README.md` e `.gitignore`.
3. Commit na branch `main`.

### Ativar GitHub Pages (URL HTTPS pública, necessária para APK/TWA)
1. Repositório → **Settings** → **Pages**.
2. **Build and deployment** → Source: **Deploy from a branch**.
3. Branch: `main` e pasta `/ (root)`. Salve.
4. Aguarde ~1 minuto. A URL será `https://SEU_USUARIO.github.io/SEU_REPOSITORIO/`.

> Nunca publique chave de API dentro do código. O app já aceita chave Gemini opcional pelo botão `⚡ GLOBAL / GEMINI LIVE` (fica salva apenas no dispositivo via `localStorage`). Para produção pública, use um backend próprio para a chave.

## 2) Gerar APK — caminho recomendado (PWABuilder + GitHub Pages)

Este projeto já inclui `manifest.webmanifest` e `icon.svg`.

1. Publique no GitHub Pages (passos acima).
2. Acesse `https://www.pwabuilder.com/`.
3. Cole a URL do GitHub Pages e clique **Start**.
4. Guia **Android** → **Generate Package**. Escolha o tipo:
   - **AAB**: ideal para Google Play Store.
   - **APK/APK (universal)**: instalável direto no celular.
5. Baixe o pacote, assine se necessário e instale/publicque.

Observação: para melhor resultado no PWABuilder, adicione também ícones PNG `192x192` e `512x512` (maskable) e referencie-os no `manifest.webmanifest`.

## 3) Alternativa profissional com Bubblewrap (Trusted Web Activity)

Requer Node.js 18+, Java JDK 17 e Android SDK (ou Android Studio).

```bash
npx @bubblewrap/cli init --manifest https://SEU_USUARIO.github.io/SEU_REPOSITORIO/manifest.webmanifest
npx @bubblewrap/cli build
```

O Bubblewrap gera um projeto Android e um `.apk`/`.aab`. Para verificar o domínio no Android, configure o arquivo `.well-known/assetlinks.json` no GitHub Pages com o SHA-256 do certificado de assinatura (o próprio Bubblewrap/PWABuilder informa o valor).

## 4) Alternativa com Capacitor (WebView nativo)

Útil se quiser empacotar tudo em um APK próprio com permissões nativas.

```bash
npm init -y
npm install @capacitor/core @capacitor/cli
npx cap init "Inteligência Fantasma" "com.autech.matrixai" --web-dir=.
npm install @capacitor/android
npx cap add android
npx cap copy android
npx cap open android
```

No Android Studio, ajuste `android/app/src/main/AndroidManifest.xml` com as permissões:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
```

Depois: **Build** → **Build Bundle(s)/APK(s)** → **Build APK(s)**.

Importante: `webkitSpeechRecognition` é específico do Chrome/WebView com os serviços de reconhecimento do Google. No APK nativo, o caminho mais confiável para voz é usar a TWA/PWABuilder ou instalar o plugin `@capacitor-community/speech-recognition` e adaptar a escuta.

## 5) Testar no celular antes do APK

- Abra a URL do GitHub Pages no Chrome Android.
- Menu → **Instalar app** / **Adicionar à tela inicial**.
- Conceda permissão de microfone quando o app pedir.
