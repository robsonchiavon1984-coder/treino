# Forja de Treino

App de treino de academia que roda no navegador, no computador e no celular. Não tem servidor, cadastro nem anúncio: os dados ficam no seu aparelho.

## O que ele faz

- **A forja.** Sua constância vira temperatura. Cada treino aquece, cada dia parado esfria 10%. A faixa ideal fica entre 950 e 1250 °C, a mesma em que o aço é forjado.
- **140 exercícios com foto de execução**, mapa dos músculos trabalhados, passo a passo, dicas e erros comuns. Dá para criar os seus, com foto.
- **Planos do seu jeito.** Gere um plano pelo perfil em um toque, escolha um dos 10 programas prontos, peça ao coach ou monte do zero. Tudo é editável: séries, repetições, carga, descanso, cadência, técnica e bi-set.
- **Modo treino.** Um exercício em foco, sugestão da carga do dia, cronômetro de descanso, recordes detectados na hora e resumo com imagem para compartilhar.
- **Nível, 30 conquistas e um desafio novo por semana.**
- **Coach com IA.** Conversa com contexto do seu histórico, treino do dia sob medida, avaliação por fotos do corpo e revisão do plano pela sua frequência real.
- **Seu corpo em 3D.** Um corpo humano de verdade, moldado pelas suas medidas (pescoço, ombros, peito, braço, antebraço, cintura, abdômen, quadril, coxa e panturrilha). O app procura o biotipo e os contornos que reproduzem cada circunferência, medindo a malha como uma fita métrica faria. Cada registro novo remodela o corpo; a linha do tempo mostra o antes e o depois, com o que aumentou e o que diminuiu. O que você ainda não mediu é estimado por altura, peso e sexo, e a tela diz o que é medida e o que é estimativa. O corpo tem pele, olhos e cabelo de verdade, luz de estúdio e relevo muscular; você escolhe o tom de pele, se o modelo tem cabelo ou cabeça raspada, e pode aproximar com a lupa. As medidas entram por uma curva contínua dos tornozelos ao pescoço, sem degraus entre uma e outra; se duas se contradizem, o modelo fica no meio-termo e a tela avisa. A divisão entre músculo e gordura é estimada pelo peso e pelo percentual de gordura (informado ou calculado pela fórmula da Marinha dos EUA). O rosto é genérico e o modelo é um manequim anatômico neutro.
- **Registro com fotos.** Frente, lado e costas junto das medidas. O coach pode estimar as circunferências pelas fotos; você confere antes de salvar, e a fita sempre vale mais que a foto.
- **Apple Watch:** em Relógio, envie o plano por Mensagens e abra o link no relógio. A página marca séries, cargas e descanso em tela cheia; no fim, mostra um código QR que o iPhone lê (Relógio → Receber) e o treino entra no histórico. O plano viaja no próprio link, sem servidor.
- **Painel do atleta.** Prontidão (músculos, sono e carga recente), fadiga por músculo em 3D, volume semanal por modalidade, planejado × realizado, constância do ano, histórico de séries, zonas de intensidade, ritmo e calendário do mês. Dá para ajustar por texto: "últimas 4 semanas", "focar na corrida".
- **Corrida, bike, natação e sono.** Registro manual de cardio e de horas dormidas, no mesmo lugar que a musculação. Não há integração com relógio: os números saem do que você anota.
- **Evolução.** Recordes e 1RM estimado por exercício, séries semanais por grupo muscular, calendário de treinos, medidas e fotos com antes e depois.
- **Ferramentas.** Treino expresso, cronômetro de intervalos, calculadora de anilhas e de 1RM.
- **Backup** em um arquivo, para levar os dados de um aparelho para outro.

## Publicar no GitHub Pages

1. Crie um repositório público (por exemplo, `forja-de-treino`).
2. Em **Add file → Upload files**, envie todo o conteúdo desta pasta: `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, `README.md`, `LICENSE` e a pasta `icons`. O `index.html` precisa ficar na raiz do repositório.
3. Em **Settings → Pages**, escolha **Deploy from a branch**, branch **main**, pasta **/ (root)** e salve.
4. Em um ou dois minutos o app abre em `https://SEU-USUARIO.github.io/forja-de-treino/`.

Para atualizar, envie o `index.html` e o `sw.js` novos por cima dos antigos. Seus dados não são afetados.

## Instalar no celular

- **iPhone:** abra o endereço no Safari, toque em Compartilhar e em **Adicionar à Tela de Início**.
- **Android:** abra no Chrome, menu ⋮ e **Instalar app**.

Depois da primeira abertura o app funciona sem internet. Só o coach com IA precisa de conexão.

## Coach com IA e a sua chave

O coach funciona de três formas:

1. **Dentro do Claude**, quando o app é aberto como página publicada lá: usa a sua conta, sem chave.
2. **Com chave de API** do Google Gemini ou da Anthropic, digitada em Coach → Opções. A chave fica guardada só no navegador do seu aparelho e não entra no backup.
3. **Copiando e colando**: o app monta o pedido, você cola em qualquer assistente e devolve a resposta.

**Nunca coloque sua chave de API em nenhum arquivo deste repositório.** Ele é público.

## Seus dados

Planos, histórico, medidas, atividades, sono e conquistas ficam no armazenamento do navegador. As fotos do corpo ficam no IndexedDB do aparelho e só saem dele quando você pede uma avaliação ao coach. Use **Ajustes → Exportar backup** de vez em quando: limpar os dados do navegador apaga tudo.

## Estrutura

```
index.html              o app inteiro: estilos, código, fontes, fotos e a malha do corpo embutidos
manifest.webmanifest    instalação na tela de início
sw.js                   cache para funcionar sem internet
icons/                  ícones do app
```

## Créditos

Fotos de execução: [Free Exercise DB](https://github.com/yuhonas/free-exercise-db), em domínio público (Unlicense). Fontes: Big Shoulders e Figtree (SIL Open Font License).

Corpo em 3D: malha humana e alvos de forma do [MakeHuman / MPFB](https://github.com/makehumancommunity/mpfb2); texturas de pele, olhos, cílios, sobrancelhas e cabelo dos recursos de sistema do [MakeHuman](http://www.makehumancommunity.org/) (cópia obtida em [makehuman-js/makehuman-data](https://github.com/makehuman-js/makehuman-data)). Os recursos do MakeHuman são distribuídos em domínio público (CC0 1.0), conforme a [licença do projeto](https://static.makehumancommunity.org/about/license.html). Os alvos que ajustam cintura, abdômen, quadril, braços e pernas foram gerados para este app. Descompressão: [tiny-inflate](https://github.com/foliojs/tiny-inflate), de Devon Govett (licença MIT, texto incluído no código). Código QR do relógio: [QR Code Generator for JavaScript](https://github.com/kazuhikoarase/qrcode-generator) (MIT) e [jsQR](https://github.com/cozmo/jsQR) (Apache 2.0); textos em `relogio/licencas.txt`.

Este app não substitui o acompanhamento de um profissional de educação física ou de um médico.
