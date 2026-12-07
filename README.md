# Captura — E-book gratuito "Guia do TEMI" (pré-lançamento TEMI 2027)

Página de captura do Preparatório TEMI 2027 (Intensive Talks + Valor Médico).
Publicada em https://gtalksmkt.github.io/captura-temi/

O botão só habilita com os quatro campos válidos (nome, e-mail, WhatsApp e tempo na Medicina Intensiva).

## Pendências
1. **Leads**: `CONFIG.ENDPOINT` no `index.html` está vazio — o pop-up aparece, mas nada é salvo.
   Criar uma planilha, colar `apps-script-leads.gs` em Extensões → Apps Script, implantar como
   App da Web (acesso: qualquer pessoa) e colar a URL `/exec` no `ENDPOINT`.
2. **Capa**: salvar em `img/capa-ebook-temi.jpg` e trocar o bloco `.b-blank` (há um comentário no HTML).
   Criar também a imagem de compartilhamento (`og:image`).
3. Conferir o título do e-book e os 4 tópicos de "Dentro do e-book".
