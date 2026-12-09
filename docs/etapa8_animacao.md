# ETAPA 08 — Animação curta com keyframes

## 1. Objetivo

Esta etapa cumpre o requisito adicional de animação do enunciado: uma animação curta, entre 10 e 30 segundos, com pelo menos um elemento em movimento. O movimento escolhido é o deslocamento do mouse sobre a mesa, com retorno à posição inicial.

É uma translação simples, sem rig, física ou scripts de animação, o que torna o resultado fácil de verificar no `.blend` e de relacionar com as matrizes de transformação estudadas na etapa 05.

## 2. Ambiente e arquivo utilizado

- Software: Blender 5.3.1 (o arquivo continua compatível com a série 5.3 usada nas etapas anteriores)
- Arquivo: `projeto/estacao_trabalho.blend`
- Objeto animado: `mouse_corpo` (coleção `05_Mouse`)
- Ação criada pelo Blender: `mouse_corpoAction`

## 3. Configuração da linha do tempo

| Propriedade | Valor anterior | Valor configurado |
|---|---:|---:|
| Frame Start | 1 | 1 |
| Frame End | 250 | 288 |
| Frame Rate | 24 fps | 24 fps |
| Duração | — | 288 ÷ 24 = **12 segundos** |

Os 12 segundos ficam dentro do intervalo sugerido pelo enunciado (10 a 30 s).

## 4. Keyframes inseridos

Foram inseridos três keyframes na propriedade **Location** de `mouse_corpo`. Somente a coordenada X muda; Y e Z permanecem constantes, então o mouse desliza no plano do tampo sem afundar nem flutuar.

| Keyframe | Quadro | Tempo | X | Y | Z | Situação |
|---|---:|---:|---:|---:|---:|---|
| 1 | 1 | 0,00 s | 1,63 | -0,68 | 2,843 | Posição inicial (a mesma salva na etapa 05) |
| 2 | 145 | 6,00 s | 2,33 | -0,68 | 2,843 | Ponto mais afastado do teclado |
| 3 | 288 | 11,96 s | 1,63 | -0,68 | 2,843 | Retorno à posição inicial |

A interpolação é a padrão do Blender, **Bézier**, que acelera o objeto no início de cada trecho e o desacelera ao se aproximar do keyframe seguinte. Por isso o movimento não começa nem termina de forma brusca. A velocidade máxima, medida no quadro 71, é de aproximadamente 0,18 unidade por segundo.

A roda de rolagem (`mouse_scroll`) não recebeu keyframes próprios: ela é filha de `mouse_corpo` (parenting configurado na modelagem) e acompanha o corpo automaticamente.

## 5. Escolha da direção e da distância

O deslocamento foi feito no sentido **positivo de X**, para a direita na câmera principal, porque o teclado fica do lado oposto. Os limites conferidos no `.blend` foram:

| Referência | Valor |
|---|---:|
| Borda direita do `teclado_base` | X = 1,182 |
| Lado esquerdo do mouse na posição inicial | X = 1,366 |
| Lado direito do mouse no quadro 145 | X = 2,594 |
| Borda direita do `mesa_tampo` | X = 3,000 |
| Superfície superior do tampo | Z = 2,700 |

Com isso, o mouse percorre 0,70 unidade, uma distância bem visível (cerca de 1,3 vez a largura do próprio mouse), e ainda sobram 0,406 unidade até a borda do tampo.

## 6. Verificação quadro a quadro

Além de reproduzir a Timeline, a posição do mouse foi avaliada em **todos os 288 quadros**, com a caixa delimitadora (bounding box) calculada em coordenadas globais. Em nenhum quadro ocorreu:

- base do mouse abaixo do tampo (Z mínimo = 2,700 em todos os quadros);
- saída dos limites do tampo;
- sobreposição com qualquer outro objeto da cena (teclado, monitor, gabinete, pés da mesa);
- saída do enquadramento da `CAM_Principal`.

A menor folga entre o mouse e o teclado foi de 0,184 unidade, nos quadros 1 e 288.

| Quadro | X da origem | X mínimo do mouse | X máximo do mouse |
|---:|---:|---:|---:|
| 1 | 1,630 | 1,366 | 1,894 |
| 73 | 1,980 | 1,716 | 2,244 |
| 145 | 2,330 | 2,066 | 2,594 |
| 217 | 1,976 | 1,712 | 2,240 |
| 288 | 1,630 | 1,366 | 1,894 |

## 7. Relação com as transformações geométricas

Cada keyframe armazena a posição do objeto em um quadro, e o Blender calcula (interpola) as posições dos quadros intermediários. No quadro 145, o deslocamento acumulado equivale a uma translação de +0,70 em X, representada em coordenadas homogêneas por:

\[
T=
\begin{bmatrix}
1&0&0&0,70\\
0&1&0&0\\
0&0&1&0\\
0&0&0&1
\end{bmatrix}
\qquad
P'=T\cdot P=
\begin{bmatrix}
1&0&0&0,70\\
0&1&0&0\\
0&0&1&0\\
0&0&0&1
\end{bmatrix}
\begin{bmatrix}
1,63\\
-0,68\\
2,843\\
1
\end{bmatrix}
=
\begin{bmatrix}
2,33\\
-0,68\\
2,843\\
1
\end{bmatrix}
\]

Em um quadro intermediário qualquer \(f\), a matriz tem a mesma forma, com \(t_x(f)\) dado pela curva Bézier entre 0 e 0,70. No retorno (quadros 145 a 288), a translação aplicada à posição do quadro 145 é a inversa, \(T^{-1}\), com \(t_x=-0{,}70\), o que devolve o mouse ao ponto inicial.

## 8. Como reproduzir e conferir

1. Abra `projeto/estacao_trabalho.blend`.
2. No Outliner, selecione `mouse_corpo`. No painel Object Properties, os campos de Location aparecem em amarelo nos quadros com keyframe e em verde nos intermediários.
3. Na Timeline (ou no Dope Sheet), os três keyframes aparecem nos quadros 1, 145 e 288.
4. Pressione Espaço para reproduzir: o mouse se desloca para a direita até o quadro 145 e volta até o quadro 288.

## 9. Evidências

- `evidencias/etapa8/curva-location-x-mouse.png`: gráfico gerado a partir dos valores reais da curva de Location X do `.blend`, avaliados em cada quadro, com os três keyframes marcados.
- `evidencias/etapa8/posicoes-keyframes.png`: quadros 1, 145 e 288 renderizados pela `CAM_Principal`, com as coordenadas de cada posição.

Os três keyframes também podem ser conferidos diretamente na Timeline do `.blend`. O gráfico da curva e os quadros renderizados acima registram as posições sem depender de uma captura adicional da interface.

## 10. Critérios de aceite

- [x] O movimento dura aproximadamente 12 segundos (288 quadros a 24 fps).
- [x] O mouse se move de forma perceptível (0,70 unidade) e não atravessa objetos, conforme a verificação nos 288 quadros.
- [x] A câmera principal mantém o mouse visível do início ao fim.
- [x] Os keyframes estão salvos no `.blend`.
