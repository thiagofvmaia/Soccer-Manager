# Soccer Manager — App Android (Capacitor + GitHub Actions)

## Como gerar o `.apk` 100% pelo celular (sem PC)

1. Crie uma conta (ou entre) no [GitHub](https://github.com) pelo navegador do celular.
2. Crie um novo repositório (ex.: `soccer-manager-app`).
3. Envie todos os arquivos desta pasta para o repositório (incluindo `package.json`, `capacitor.config.json`, a pasta `www/` e a pasta `.github/workflows/build-apk.yml`).
4. Abra a aba **Actions** do repositório no GitHub.
5. Clique no workflow **Build Android APK (Capacitor)** (ele inicia automaticamente ao enviar os arquivos, ou clique em **Run workflow**).
6. Aguarde cerca de 3 minutos. Quando aparecer o ícone verde ✔, role até **Artifacts** e baixe **`soccer-manager-apk`**.
7. Descompacte o `.zip` no celular e toque em `app-debug.apk` para instalar (habilite "Instalar apps desconhecidos" se o Android solicitar).

## Como atualizar o jogo depois
Sempre que tiver uma nova versão do `soccer-manager.html`, substitua o arquivo `www/index.html` no repositório do GitHub — o GitHub Actions vai gerar automaticamente um novo `.apk`.
