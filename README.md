# ETA | Passagem de Turno

Aplicativo web para preencher o relatório operacional da Estação de Tratamento de Água, consultar o histórico local e gerar a prévia A4 em JPG para compartilhamento.

## Arquivos

- `index.html`: aplicativo.
- `manifest.webmanifest`: configuração de instalação como PWA.
- `sw.js`: cache básico para abrir o aplicativo após a primeira visita.

## Publicar com GitHub Pages

1. Abra **Settings** deste repositório.
2. Entre em **Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**.
4. Escolha a branch **main** e a pasta **/(root)** e salve.
5. Aguarde o GitHub Pages publicar e abra a URL exibida nessa página.

## Observação sobre os dados

Nesta versão, os relatórios são armazenados no `localStorage` do navegador/dispositivo. O histórico não é sincronizado entre celulares ou operadores. Para histórico compartilhado, será necessário integrar um banco de dados online e autenticação.
