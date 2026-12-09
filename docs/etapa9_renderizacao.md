# ETAPA 09 — Renderizações finais e vídeo

Foi utilizada uma ferramenta de Inteligência Artificial generativa (Claude) como apoio nesta etapa e na etapa 08, para configurar a cena pela API Python do Blender (`bpy`), verificar os resultados e organizar a documentação. Todos os valores registrados abaixo foram lidos do próprio `.blend` e dos arquivos gerados.

## 1. Objetivo

Produzir as imagens finais da estação de trabalho e o vídeo da animação criada na etapa 08, registrando as configurações efetivamente usadas.

## 2. Motor de renderização

Foi mantido o **EEVEE** (`BLENDER_EEVEE`), o mesmo motor já configurado no arquivo e usado nas prévias de iluminação da etapa 07. Como o motor não mudou, a iluminação e os materiais definidos nas etapas 06 e 07 não precisaram ser revisados.

O EEVEE é um renderizador em tempo real baseado em rasterização. Ele foi escolhido por produzir imagens de boa qualidade em poucos segundos por quadro, o que viabiliza a renderização dos 288 quadros da animação.

## 3. Câmeras

| Câmera | Uso | Posição (X, Y, Z) | Rotação (X, Y, Z) | Distância focal |
|---|---|---|---|---:|
| `CAM_Principal` | Visão geral e vídeo | (6,0; -9,5; 6,0) | (71,09°; 0°; 32,28°) | 34 mm |
| `CAM_Detalhe` | Enquadramento de detalhe | (3,1; -4,3; 4,35) | (71,22°; 0°; 32,89°) | 42 mm |

A `CAM_Detalhe` foi criada nesta etapa, na coleção `06_Luzes_Camera`. Ela aponta para o centro do conjunto teclado e mouse (ponto 0,72; -0,62; 2,86) e mostra os dois objetos inteiros, com o gabinete e o monitor ao fundo. A `CAM_Principal` continua sendo a câmera ativa da cena.

## 4. Imagens finais

| Arquivo | Câmera | Resolução | Amostras (EEVEE) | Formato | Tempo aproximado |
|---|---|---|---:|---|---:|
| `renders/render_geral_estacao.png` | `CAM_Principal` | 1920 × 1080 | 64 | PNG, RGB, 8 bits | 39 s |
| `renders/render_detalhe_teclado_mouse.png` | `CAM_Detalhe` | 1920 × 1080 | 64 | PNG, RGB, 8 bits | 2 min 31 s |

As duas imagens foram feitas no quadro 1 (mouse na posição inicial). Elas foram conferidas em tamanho real: sem objetos cortados por acidente, com sombras de contato visíveis sob o teclado e o mouse, as teclas distintas e as bordas do tampo nítidas. O monitor aparece cortado na parte de cima da imagem de detalhe por escolha de enquadramento, já que o foco é o conjunto teclado e mouse.

**Imagem geral:** mostra os cinco elementos da estação e a mesa inteira, com os quatro pés.

**Imagem de detalhe:** evidencia a modelagem (teclas distribuídas pelos dois modificadores Array de `teclado_teclas`, superfície suavizada do mouse), os materiais (madeira do tampo, carcaças cinza-azuladas, tela escura) e a iluminação (sombras suaves produzidas pelas duas luzes de área de tamanho 4).

## 5. Vídeo da animação

| Propriedade | Valor |
|---|---|
| Arquivo | `renders/animacao_mouse.mp4` |
| Motor | EEVEE, 16 amostras |
| Câmera | `CAM_Principal` |
| Resolução | 1280 × 720 (100%) |
| Taxa de quadros | 24 fps |
| Quadros | 1 a 288 (288 quadros) |
| Duração | 12,0 s |
| Contêiner e codec | MPEG-4 (`.mp4`), H.264 (perfil High), `yuv420p` |
| Tamanho | 396 KB |
| Tempo de renderização | aproximadamente 87 min (cerca de 18 s por quadro) |

A resolução de 1280 × 720 e as 16 amostras foram escolhidas para manter o tempo de renderização viável. Com 64 amostras, cada quadro levaria cerca de 4 vezes mais. O ruído residual dessa amostragem é pequeno e não compromete a leitura do movimento.

### Como o vídeo foi produzido

1. O `.blend` foi configurado para saída **FFmpeg Video**, contêiner **MPEG-4**, codec **H.264**, qualidade **High** e caminho `//../renders/animacao_mouse_`. Um teste curto confirmou que esse caminho gera um MP4 H.264 a 24 fps diretamente pelo **Render > Render Animation**.
2. Para não perder trabalho caso a renderização longa fosse interrompida, a animação foi renderizada como **sequência de 288 imagens PNG** com essas mesmas configurações de motor, câmera, resolução e amostras. É a alternativa prevista no passo 7 desta etapa.
3. A sequência foi codificada em H.264 com o FFmpeg (`libx264`, CRF 20, preset `medium`, 24 fps), equivalente à qualidade High do Blender.

Quem renderizar pelo menu **Render > Render Animation** com o arquivo como está obterá o mesmo vídeo, com o nome `renders/animacao_mouse_0001-0288.mp4` (o Blender acrescenta o intervalo de quadros ao nome).

## 6. Conferência do vídeo fora do Blender

| Verificação | Resultado |
|---|---|
| Duração | 12,000 s |
| Quadros contados no arquivo | 288 |
| Resolução e proporção | 1280 × 720 (16:9) |
| Quadros pretos (`blackdetect`) | nenhum |
| Movimento | o mouse vai até o ponto mais à direita em 6 s e volta à posição inicial em 12 s |
| Legibilidade | todos os objetos visíveis do início ao fim; o mouse não sai do quadro |

## 7. Configurações gravadas no `.blend`

O arquivo foi salvo com as configurações do vídeo, para que **Render > Render Animation** reproduza o resultado entregue:

- Render Engine: EEVEE; Render Samples: 16
- Output: 1280 × 720, 100%, 24 fps, quadros 1–288
- File Format: FFmpeg Video; Container: MPEG-4; Video Codec: H.264; Output Quality: High
- Output Path: `//../renders/animacao_mouse_`

Para refazer as imagens finais, altere temporariamente a resolução para 1920 × 1080 e as amostras para 64, escolha a câmera (`CAM_Principal` ou `CAM_Detalhe`, com Ctrl+Numpad 0) e use **Render > Render Image** no quadro 1.

## 8. Evidências

- `renders/render_geral_estacao.png` e `renders/render_detalhe_teclado_mouse.png`: imagens finais.
- `renders/animacao_mouse.mp4`: vídeo da animação.
- `evidencias/etapa9/quadros-do-video.png`: seis quadros extraídos do MP4 entregue, mostrando o deslocamento do mouse ao longo dos 12 s.

As configurações de saída foram conferidas no próprio `.blend` e estão registradas na seção 7; o painel Output Properties pode ser aberto durante a demonstração.

## 9. Critérios de aceite

- [x] Há imagens renderizadas finais (geral e detalhe) e registros do processo.
- [x] Há um vídeo reproduzível, com o mouse em movimento.
- [x] Câmeras, motor, resolução e formato estão anotados conforme o arquivo real.
- [x] O `.blend` abre e reproduz a animação (conferido na etapa 10).
