# Proposta Comercial 89.7 FM — App para celular

Este pacote funciona exatamente como o app do Contrato 89 FM, só que preenche a
**página 5** da proposta comercial de 6 páginas (a tabela de "Pacotes comerciais"),
mantendo as outras 5 páginas do PDF intactas.

## Arquivos
- `index.html` — o formulário (app principal)
- `manifest.json` / `service-worker.js` — configuração do PWA (funciona offline, ícone próprio)
- `proposta_template.pdf` — o PDF original de 6 páginas, usado como modelo para gerar o preenchido
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `logo.png` — ícones com a logo 89.7 FM

**Importante:** mantenha todos os arquivos juntos, na mesma pasta.

## Instalação no iPhone
Mesmo processo do outro app:
1. Hospede os arquivos (GitHub Pages, Netlify, etc.) — veja o LEIA-ME do primeiro app para o passo a passo.
2. Abra o link pelo **Safari**.
3. Toque em Compartilhar → **"Adicionar à Tela de Início"**.

## Como funciona
- Preencha o nome do cliente e até 6 linhas de pacotes (mídia, frequência, mídia diária, mídia mensal, investimento) e o investimento total.
- **"Gerar PDF preenchido e enviar"**: gera o PDF completo de 6 páginas com a página 5 preenchida, e abre o menu de compartilhar do celular para escolher o WhatsApp e o contato.
- **"Enviar apenas resumo em texto"**: abre o WhatsApp direto com um resumo em texto dos pacotes, sem gerar PDF.
- Linhas deixadas em branco no formulário aparecem em branco no PDF também — não precisa preencher todas as 6.
