# ETAPA 10 — Verificação do projeto completo

## 1. Objetivo

Testar o projeto inteiro antes de escrever o artigo e preparar a defesa, confirmando que cada exigência técnica do enunciado tem uma evidência verificável e que arquivo, imagens e vídeo correspondem à mesma versão.

## 2. Verificação prática

### 2.1. Reabertura do `.blend`

O arquivo `projeto/estacao_trabalho.blend` foi copiado para **outra pasta**, reaberto e inspecionado. Todos os elementos continuam presentes:

| Item | Encontrado no arquivo |
|---|---|
| Versão | salvo no Blender 5.3.1 (formato de arquivo 5.3) |
| Objetos | 28: 24 malhas, 2 câmeras, 2 luzes |
| Coleções | `01_Mesa` (5), `02_Gabinete` (8), `03_Monitor` (4), `04_Teclado` (5), `05_Mouse` (2), `06_Luzes_Camera` (4) |
| Materiais | 7, todos com Principled BSDF: `MAT_Madeira_Tampo`, `MAT_Grafite_Gabinete`, `MAT_Cinza_Carcacas`, `MAT_Tela_Escura`, `MAT_Metal_Grades`, `MAT_Metal_Mesa`, `MAT_Azul_Botao` |
| Câmeras | `CAM_Principal` (34 mm, câmera ativa) e `CAM_Detalhe` (42 mm) |
| Luzes | `LUZ_Principal_Area` (Area, 1500 W) e `LUZ_Secundaria_Area` (Area, 500 W) |
| Keyframes | `mouse_corpo` → Location nos quadros 1, 145 e 288 (X = 1,63 → 2,33 → 1,63) |
| Objetos animados | somente `mouse_corpo` (a `mouse_scroll` acompanha por parenting) |

O arquivo foi comparado, objeto por objeto, com a versão da `main` anterior a esta entrega. As únicas diferenças são as previstas nas etapas 08 e 09: a ação de animação do mouse, a nova `CAM_Detalhe`, o intervalo de quadros (1–250 → 1–288) e as configurações de saída (1920 × 1080 PNG → 1280 × 720 MP4). Posições, rotações, escalas, modificadores e materiais de todos os demais objetos permanecem idênticos.

### 2.2. Coerência entre arquivo, renders e vídeo

Com o `.blend` reaberto, os quadros 1 e 145 foram renderizados novamente com as configurações salvas no arquivo e comparados pixel a pixel com os quadros usados no vídeo:

| Comparação | Diferença média (escala 0–255) |
|---|---:|
| Render de teste × quadro original usado no vídeo (quadro 1) | 0,000 (idênticos) |
| Render de teste × quadro original usado no vídeo (quadro 145) | 0,000 (idênticos) |
| Quadros do MP4 × quadros originais (1, 145, 288) | 0,45 a 0,54 (apenas compressão H.264) |

Isso confirma que o vídeo entregue corresponde ao arquivo salvo. Os quadros do MP4 apresentam pequenas diferenças de compressão H.264 em relação às imagens originais.

O vídeo foi aberto fora do Blender: 12,000 s, 288 quadros, 1280 × 720, H.264, 24 fps e nenhum quadro preto.

### 2.3. Visualização Solid, Material Preview e Rendered

A verificação original foi feita em modo sem interface gráfica. Na revisão independente, o arquivo também abriu no Blender com a cena visível em Solid. As capturas de viewport das etapas 04 a 06 e os renders das etapas 07 e 09 permitem comparar a visualização de trabalho com o resultado final. Material Preview e Rendered podem ser mostrados ao vivo seguindo a seção 5.

### 2.4. Recursos externos (Pack Resources)

O arquivo não usa imagens externas nem bibliotecas vinculadas (`bpy.data.images` contém apenas o `Render Result` e `bpy.data.libraries` está vazio). **File > External Data > Pack Resources** foi executado e não havia nada a empacotar. O `.blend` abriu e renderizou normalmente a partir de outra pasta, então **não há dependências pendentes**.

## 3. Problemas verificados

| Problema a evitar | Resultado |
|---|---|
| Recursos ausentes | Nenhum: sem texturas externas ou bibliotecas. |
| Partes modeladas fora de câmera | Nenhuma: as 24 malhas ficam inteiras dentro da `CAM_Principal` nos quadros 1, 145 e 288. |
| Mouse que atravessa a mesa | Não ocorre: base em Z = 2,700 nos 288 quadros e nenhuma sobreposição com outros objetos (etapa 08). |
| Vídeo diferente do `.blend` | Não: os renders de teste coincidem com os quadros originais usados na codificação; o MP4 apresenta apenas as diferenças esperadas da compressão H.264. |
| Capturas sem correspondência com o resultado | Os valores das etapas 05 a 07 conferem com o arquivo (mouse em 1,63; -0,68; 2,843 com escala 0,264; 0,418; 0,143; teclado girado 5,00° em Z; luzes de 1500 W e 500 W; câmera de 34 mm). Observação: a etapa 07 registra 1920 × 1080 como resolução do arquivo; a etapa 09 alterou a saída para 1280 × 720 (vídeo), e as imagens finais continuam em 1920 × 1080. |
| Afirmações de técnicas não usadas | As técnicas citadas no README existem no arquivo: `monitor_carcaca` tem 16 vértices e 14 faces (cubo + Inset Faces + extrusão); `mouse_corpo` é uma esfera UV de 482 vértices com Shade Smooth; o botão de energia e a roda de rolagem são cilindros de 32 lados; `teclado_teclas` usa dois modificadores Array (10 × 3 = 30 teclas); `mouse_scroll` é filha de `mouse_corpo`. |
| Arquivo principal sem backup | Cada versão do `.blend` fica preservada no histórico do Git (via Git LFS) a cada PR integrado à `main`. |

## 4. Matriz de evidências

| Exigência do PDF | Evidência registrada |
|---|---|
| Objetos modelados pela equipe | `projeto/estacao_trabalho.blend` (24 malhas em 6 coleções); Outliner: `evidencias/etapa_04/18_outliner_organizado.png.png`; modelagem: `evidencias/etapa_04/08` a `15`; Edit Mode (vértices, arestas e faces): `evidencias/etapa_02/01` a `03` |
| Geometria e extrusão | Extrusão: `evidencias/etapa_02/04_extrusao.png.png` e `evidencias/etapa_04/10_monitor_extrusao.png.png`; modificadores Array: `evidencias/etapa_04/12_teclado_modificadores.png.png`; contagem de vértices e faces conferida no `.blend` (seção 3) |
| Translação, rotação, escala | `docs/etapa5_transformacoes.md`; `evidencias/etapa5/posicao-mouse-antes-depois.png`, `translacao-rotacao.png`, `escala-mouse.png`; translação animada: `docs/etapa8_animacao.md` (seção 7) |
| Materiais ou texturas | `docs/etapa6_materiais.md`; `evidencias/etapa6/material-madeira-tampo.png`; resultado em `renders/render_detalhe_teclado_mouse.png` |
| Iluminação e câmera | `docs/etapa7_iluminacao_camera.md`; `evidencias/etapa7/iluminacao-completa.png`, `iluminacao-sem-principal.png`, `iluminacao-sem-secundaria.png`; câmeras na seção 3 de `docs/etapa9_renderizacao.md` |
| Renderização | `renders/render_geral_estacao.png`, `renders/render_detalhe_teclado_mouse.png`; configuração em `docs/etapa9_renderizacao.md` |
| Animação | Keyframes no `.blend` (`mouse_corpoAction`); `renders/animacao_mouse.mp4`; `evidencias/etapa8/curva-location-x-mouse.png`, `posicoes-keyframes.png`; `evidencias/etapa9/quadros-do-video.png` |
| Demonstração | `.blend` reaberto em outra pasta, com render reproduzido idêntico ao vídeo: `evidencias/etapa10/comparacao-blend-video.png` e `evidencias/etapa10/relatorio-verificacao.json`; instruções na seção 5 |
| Artigo | Conferir após a etapa 11, na etapa 12 |

## 5. Instruções breves para a demonstração

```bash
git fetch origin
git checkout <branch-do-PR>   # ou main, após o merge
git lfs pull
```

1. Abra `projeto/estacao_trabalho.blend` no Blender 5.3 ou posterior.
2. Alterne o viewport entre **Solid**, **Material Preview** e **Rendered** (tecla Z) para mostrar a diferença entre a visualização de trabalho e o resultado final.
3. Pressione **Espaço** para reproduzir a animação: o mouse vai para a direita e volta em 12 s.
4. Selecione `mouse_corpo` e mostre os keyframes na Timeline (quadros 1, 145 e 288).
5. Pressione **F12** para renderizar o quadro atual pela `CAM_Principal`.
6. Abra `renders/animacao_mouse.mp4` e as duas imagens de `renders/` fora do Blender.

## 6. Limitações registradas

- A Timeline e o painel Output Properties podem ser exibidos na demonstração. As evidências persistentes são o `.blend`, o gráfico da curva de animação, os quadros renderizados, o vídeo e as configurações registradas neste repositório.
- O vídeo usa 16 amostras de EEVEE para manter o tempo de renderização viável; um leve ruído pode aparecer no tampo da mesa.
- Em revisão independente do PR, foi feito checkout da branch com Git LFS. O `.blend` abriu no Blender 5.3.0; foram conferidos objetos, câmeras, luzes, materiais, 288 posições do mouse e a leitura integral dos 288 quadros do MP4.

## 7. Critérios de aceite

- [x] Cada linha da matriz aponta para evidência verificável.
- [x] Projeto, imagens e vídeo correspondem à mesma versão (quadros originais coincidem com o render de teste; o MP4 tem diferenças normais de compressão). *Repetir a conferência na `main` após o merge.*
- [x] Outra pessoa fez checkout do PR com Git LFS, abriu o `.blend` e conferiu os resultados e a animação.
- [x] Pendências corrigidas ou registradas como limitação real (seção 6).
