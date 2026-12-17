# Cappe in Miami

Jogo web de ação top-down em HTML, CSS e JavaScript, feito por **Victor Cappellesso**.

**Versão atual: 1.000420**

## Como jogar

1. Baixe e extraia o ZIP.
2. Abra a pasta `Cappe-in-MiamiWeb`.
3. Dê duplo clique em `index.html`.

Não precisa instalar nada para jogar sozinho, História, treino e modos locais. Recursos online, ranking e save em nuvem precisam do servidor do jogo.

## O jogo

- História fechada com **400 capítulos**.
- **416 mapas**.
- **8 personagens** desbloqueáveis pela História.
- **24 skins** de personagem (3 fileiras de 8).
- **32 máscaras** (4 fileiras de 8), cada uma com habilidade própria.
- Escolha de 3 armas básicas no começo da fase: Punhos, Taco ou Pistola.
- Skin Grêmio “Tricolor”.
- Modos de jogo, treino, Boss Rush, Novo Jogo+, desafio diário e co-op.
- Diário com centenas de entradas.
- **12 idiomas**.

## Personagens

Richard começa liberado. Dennis, Tony, Rasmus, Lia, Iara, Nara e Madame Piranha são desbloqueados avançando na História. Cada personagem tem bônus, desvantagem e habilidade diferente.

## Gráficos e desempenho

O jogo foi otimizado para rodar também em PC fraco, sem placa de vídeo, e em internet ruim de escola.

- Padrão inicial: **MUITO BAIXO**, com resolução normal.
- Qualidades: **MUITO ALTO, ALTO, MÉDIO, BAIXO e MUITO BAIXO**.
- Modo automático mirando 60 FPS.
- Configurações completas de gráficos, upscale, FPS, efeitos, luz, tela e cor.
- Recursos estilo DLSS, FSR e XeSS são aproximações feitas para a web, não tecnologias nativas da NVIDIA, AMD ou Intel.
- Mapas, idiomas e artes pesadas carregam só quando necessários.
- ZIP atual com cerca de **8,8 MB**.

Se o jogo travar, deixe o gráfico em **MUITO BAIXO** ou use o automático. Para conferir o desempenho, ligue **Mostrar FPS** nas configurações.

## Controles

Teclado, mouse, toque no celular e controle são suportados. Teclas e botões podem ser remapeados nas opções. No começo da fase, escolha a arma básica e avance limpando as salas, abrindo portas, quebrando vidros e derrotando os inimigos e chefes.

## Save

O progresso fica salvo no navegador. Saves antigos continuam abrindo nas versões novas. Também dá para exportar e importar o save nas opções.

## Estrutura

```text
Cappe-in-MiamiWeb/
├── index.html
├── assets/
├── css/
├── js/
├── fonts/
├── server/
├── docs/
├── extras-opcionais/
└── VERSION.txt
```

## Servidor

A pasta `server/` traz o servidor do jogo para recursos online. Publicar na internet exige servidor, domínio e certificado próprios.

## Créditos

Criado por **Victor Cappellesso**.
