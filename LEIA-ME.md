# EducaMapa – como publicar

## 1. Planilha + Apps Script
1. Crie uma Planilha Google nova (não compartilhe com o público).
2. Extensões > Apps Script. Apague o conteúdo, cole o arquivo Code.gs e salve.
3. Configurações do projeto > Propriedades do script: crie MASTER_USER e MASTER_SENHA.
4. Implantar > Nova implantação > App da Web. Executar como: Eu. Quem pode acessar: Qualquer pessoa.
5. Autorize e copie o endereço que termina em /exec.

## 2. GitHub Pages
1. Abra o config.js e cole o endereço entre as aspas.
2. Envie para a raiz do repositório: index.html, config.js, manifest.json, sw.js e os 4 arquivos icon.
3. Settings > Pages > Deploy from a branch > main > /(root).

Não envie para o GitHub planilhas, backups ou a senha.

## 3. Instalar
- Computador (Chrome/Edge): abra o link; o ícone aparece na aba. Use "Instalar" na barra de endereço.
- Android (Chrome): menu ⋮ > Adicionar à tela inicial.
- iPhone (Safari): Compartilhar > Adicionar à Tela de Início.

## Uso
- "Salvar na planilha" envia os dados deste aparelho; "Baixar da planilha" traz para outro.
- Os dados também ficam no navegador de cada aparelho, sem criptografia. Não use em computador compartilhado.
