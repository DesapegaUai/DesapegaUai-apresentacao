# Apresentação DesapegaUai

Página única que apresenta o marketplace DesapegaUai, com as cores, a fonte e as telas do próprio site. Faz parte do projeto acadêmico do grupo ByteForce, do curso de Análise e Desenvolvimento de Sistemas da UNIVIÇOSA.

A página tem, em ordem:

1. As telas reais do site no computador e no celular.
2. Um simulador do raio de busca.
3. Os números do sistema.
4. O problema: os grupos de mensagens e de redes sociais comparados com o DesapegaUai.
5. As três promessas: o que está perto aparece primeiro, o chat chega em 143 ms e a avaliação de quem comprou.
6. Os recursos.
7. A confiança.
8. Os testes e a stack.
9. A equipe e os próximos passos.
10. As dúvidas.
11. A chamada final.

## Abrir

Dê dois cliques em `index.html`. As fontes Plus Jakarta Sans e JetBrains Mono vêm do Google Fonts, então é preciso internet para a página aparecer com a tipografia certa.

Para abrir como um site de verdade, em `http://localhost:4517`:

```
node ferramentas/servidor.cjs
```

## Publicação

A página está no ar em **https://desapegauai-apresentacao.vercel.app** (projeto `desapegauai-apresentacao` na conta Vercel "Rhayane's projects", publicado em 29/11/2026).

O código fica em https://github.com/DesapegaUai/DesapegaUai-apresentacao, separado do sistema, que fica em https://github.com/DesapegaUai/DesapegaUai.

Para publicar de novo depois de mudar algo, rode nesta pasta:

```
npx vercel deploy --prod --yes
```

O `.vercelignore` define o que sobe: só o `index.html` e as imagens que ele usa. As ferramentas, este README e o `.env.local` (credencial criada pelo Vercel) ficam de fora.

## Estrutura

```
DesapegaUai-apresentacao/
├── index.html                      a página inteira: estilos, textos, simulador e animações
├── img/
│   ├── marca/
│   │   ├── logo-principal.svg      logo para fundo claro (o mesmo do site)
│   │   ├── logo-negativo.svg       logo para fundo escuro (rodapé)
│   │   └── carinha-desapegauai.svg a carinha "Uai" (o favicon do site)
│   ├── ilustracoes/
│   │   └── caixa-desapegauai.webp  a caixa do desapego, na chamada final
│   └── telas/
│       ├── computador-inicio.webp  início do site no computador (no topo da página)
│       ├── celular-chat.webp       chat no celular (no topo da página)
│       ├── computador-mapa.webp    mapa de anúncios no computador (guardada)
│       └── computador-chat.webp    chat no computador (guardada)
├── ferramentas/
│   └── servidor.cjs                servidor local em http://localhost:4517
└── README.md
```

Detalhes:

- **Carinha "Uai":** aparece no cartão do DesapegaUai e no ícone da aba.
- **Caixa do desapego:** é a do site, com os galhos em lima (#b4ec6c) e sem a borda branca deles, para aparecerem limpos no fundo verde. A original continua em `DesapegaUai/frontend/public/img/`.
- **Telas:** são capturas reais do site, com o visual de 29/11/2026. As duas guardadas não aparecem na página e não sobem para o Vercel.

## Cores

As cores são as do site, com os mesmos valores de `frontend/src/styles/global.css`:

| Uso | Cor |
| --- | --- |
| Verde principal | `#3e8b22` |
| Verde claro | `#4ca02b` |
| Lima | `#82c03a` |
| Título | `#0f3d20` |
| Fundo suave | `#eff6eb` |

No `index.html` elas ficam no começo do `<style>`, em `:root`.

## Simulador do raio

O simulador conta quantas cidades e bairros da Zona da Mata ficam dentro do raio, a partir do centro de Viçosa:

- A distância é em linha reta, a mesma conta que o site faz.
- Os dados vêm de `DesapegaUai/backend/database/dados/zona-da-mata.json.gz`: 142 cidades e 7.962 bairros.
- Ficam dentro do `index.html`, na constante `ZONA`, já com a distância de cada cidade e o total de bairros a cada km, de 1 a 300.

Se a base de cidades mudar, refaça a constante com a mesma conta.

## De onde vêm os dados

Os textos e números foram conferidos com o sistema em 29/11/2026:

- **Recursos:** o código do `DesapegaUai` (backend e frontend), incluindo o que entrou depois do `RELATORIO.md`, de 25 a 29/11.
- **Testes da API:** `npm test` rodado em 29/11, num banco separado (`DB_NAME=desapegauai_testes`). Resultado: 373 de 373, em 37 arquivos.
- **Testes no navegador:** `npm run e2e` rodado em 29/11, com banco e portas próprios dos testes. Resultado: 97 de 97, em 18 arquivos.
- **Auditoria de segurança:** 115 de 115, em `docs/seguranca/auditoria-de-seguranca.md`, feita em 21/11 e atualizada em 24/11. Os tempos de resposta e o SQL injection também vêm de lá.
- **Outros navegadores:** rodada de 24/11, registrada no `RELATORIO.md`.
- **Commits:** `git log origin/main`. São 153, de 4 a 29/11/2026.
- **Exemplos nos cartões:** o sofá de R$ 780, a air fryer de R$ 260 e a bicicleta de R$ 850 são anúncios de exemplo do banco (`database/seed.sql`). As distâncias e a nota 8,4 são ilustrativas, e os cartões dizem isso.
- **Equipe e próximos passos:** `RELATORIO.md`, sem os passos que já foram feitos (aviso de mensagem com o site fechado e cópia de segurança diária).
