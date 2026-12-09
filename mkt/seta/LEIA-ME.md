# LP Seta · Megasult

Landing page de captação de leads quentes para o Seta (ERP para varejo calçadista), revendido pela Megasult no PR e em SC.

## Estrutura

```
lp-seta-megasult/
├── index.html      página completa (HTML, CSS e JS num arquivo só)
└── assets/         imagens (webp, gif e svg)
```

Não tem build nem dependências. Basta subir a pasta inteira para a hospedagem, mantendo `assets/` ao lado do `index.html`.

## Formulário (já integrado)

- Campos: Nome da loja, CNPJ e WhatsApp.
- Máscara e validação no navegador: CNPJ com dígitos verificadores e WhatsApp com DDD (10 ou 11 dígitos). Cada campo mostra uma mensagem de erro própria.
- Campo-armadilha escondido (`website`) contra robôs.
- Envio: `POST` em JSON (`text/plain`, `mode: no-cors`) para o Apps Script da Megasult, que já está publicado:
  `https://script.google.com/macros/s/AKfycbxYaP0SrO7VQxck5mTtflmPbL_OMZ2cD2TjkVxczkETG0LD0AIvnSGZGFExTA-f4sRn/exec`
- Corpo enviado: `{ loja, cnpj, whatsapp, origem: "LP Seta - formulário", pagina }`. O campo `pagina` leva a URL completa, com UTMs e gclid.
- O script grava na aba **Leads Seta** da planilha e manda o e-mail "Lead quente SETA" para a Megasult.
- Depois do envio, o formulário é trocado pela mensagem de sucesso (`#leadOk`).

Para trocar a URL do script, procure `SCRIPT_URL` no fim do `index.html`.

## Rastreamento

- Já tem o GA4 `G-CKXV8R6DXY` no `<head>`. **Confirme o ID antes de publicar.** Se a Megasult usa GTM, troque o snippet do gtag pelo do GTM.
- Eventos (enviados ao `dataLayer` e ao `gtag`):
  - `lead_seta`: formulário enviado com sucesso. Marcar como evento-chave no GA4 e importar como conversão no Google Ads.
  - `clique_whatsapp`: clique em qualquer botão de WhatsApp, com o parâmetro `origem` = `hero`, `cta-final` ou `flutuante`.

## WhatsApp

Os três botões (no topo, na chamada final e o flutuante) abrem `wa.me/5541991491161` com a mensagem pronta: "Olá! Vim pelo site da Megasult e quero conhecer o Seta."

## Partes interativas

- **Abas de soluções:** trocam texto e imagem sem recarregar a página.
- **Chat do Seta IA:** animação em JS que começa quando a seção aparece na tela. As perguntas da esquerda são botões que pulam para cada resposta. Para quem configurou o aparelho para reduzir animações (`prefers-reduced-motion`), mostra a resposta pronta.
- **FAQ:** usa `<details>` nativo do HTML.

## Pendências de conteúdo

- **Logo da Megasult:** o topo mostra "Megasult" em texto. Se houver o arquivo do logo (SVG ou PNG), troque pelo `<img>`.
- **Números do chat do Seta IA:** são ilustrativos, e a página informa isso embaixo do chat.
- **Política de privacidade:** usar o mesmo link ou modal da LP da Megasult. Recomendado por causa do formulário com CNPJ e WhatsApp (LGPD).
