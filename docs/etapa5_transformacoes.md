# Etapa 05 — Transformações Geométricas no Blender

## 1. Objetivo

A Etapa 05 tem como objetivo demonstrar a aplicação de transformações geométricas tridimensionais no modelo da estação de trabalho desenvolvido no Blender, utilizando operações de translação, rotação e escala.

As transformações foram aplicadas a componentes já existentes no projeto, permitindo observar como alterações nas coordenadas, na orientação e nas dimensões dos objetos modificam sua representação na cena.

Também foi utilizado um exemplo real do modelo para demonstrar a representação de uma translação por meio de matrizes homogêneas 4×4.

## 2. Ambiente e arquivo utilizado

- Software: Blender 4.5.11 LTS
- Arquivo: `projeto/estacao_trabalho.blend`
- Branch: `etapa5-transformacoes`

As alterações foram realizadas diretamente no modelo tridimensional da estação de trabalho.

## 3. Transformações realizadas

### 3.1. Translação do mouse

A primeira transformação foi aplicada ao objeto `mouse_corpo`, deslocando-o no sentido negativo do eixo X.

O deslocamento foi de 0,15 unidade, mantendo as coordenadas Y e Z inalteradas.

| Coordenada | Valor inicial | Valor final |
|---|---:|---:|
| X | 1,78 | 1,63 |
| Y | -0,68 | -0,68 |
| Z | 2,83 | 2,83 |

A operação foi realizada por meio da alteração da coordenada X do objeto.

A roda do mouse (`mouse_scroll`) acompanha o corpo devido à relação de parentesco configurada no modelo, preservando a composição do componente.

### 3.2. Rotação do teclado

A segunda transformação foi aplicada ao conjunto do teclado, composto por cinco objetos:

- `teclado_base`;
- `teclado_teclas`;
- `teclado_espaco`;
- `teclado_auxiliar_01`;
- `teclado_auxiliar_02`.

Foi aplicada uma rotação final de 5 graus em torno do eixo Z, utilizando como pivô o ponto aproximado:

\[
C=(0,15;\,-0,70;\,2,855)
\]

A transformação foi aplicada às cinco peças em conjunto, preservando a organização relativa entre elas.

| Propriedade | Valor inicial | Valor final |
|---|---:|---:|
| Rotação X | 0° | 0° |
| Rotação Y | 0° | 0° |
| Rotação Z | 0° | 5° |

A rotação modificou a orientação do teclado em relação aos demais componentes da estação de trabalho, mantendo suas peças alinhadas entre si.

### 3.3. Escala do mouse

A terceira transformação foi aplicada ao objeto `mouse_corpo`, utilizando um fator de escala uniforme de 1,1.

Isso corresponde a um aumento de 10% nas três dimensões do objeto.

| Eixo | Escala inicial | Escala final |
|---|---:|---:|
| X | 0,24 | 0,264 |
| Y | 0,38 | 0,418 |
| Z | 0,13 | 0,143 |

A escala foi aplicada proporcionalmente, preservando o formato original do mouse.

A roda permanece vinculada ao corpo por meio da relação de parentesco, acompanhando visualmente a ampliação.

## 4. Verificação do modelo

Após as transformações, foi realizada uma verificação visual dos componentes no ambiente tridimensional.

Foram observados os seguintes resultados:

- O mouse permaneceu apoiado sobre a mesa após a translação.
- A roda acompanhou o deslocamento e a ampliação do corpo do mouse.
- O teclado permaneceu montado após a rotação de suas cinco peças.
- A ampliação do mouse preservou suas proporções.
- Os componentes permaneceram posicionados de maneira visualmente coerente, sem interseções indesejadas observadas durante a inspeção.

## 5. Aplicação de matrizes homogêneas

Para demonstrar matematicamente a translação realizada no Blender, foi utilizado o ponto inicial do objeto `mouse_corpo`:

\[
P=
\begin{bmatrix}
1,78\\
-0,68\\
2,83\\
1
\end{bmatrix}
\]

A coordenada 1 acrescentada ao vetor permite representar o ponto em coordenadas homogêneas.

A matriz de translação utilizada foi:

\[
T=
\begin{bmatrix}
1&0&0&-0,15\\
0&1&0&0\\
0&0&1&0\\
0&0&0&1
\end{bmatrix}
\]

O novo ponto é obtido pela multiplicação:

\[
P'=T\cdot P
\]

Substituindo os valores:

\[
P'=
\begin{bmatrix}
1&0&0&-0,15\\
0&1&0&0\\
0&0&1&0\\
0&0&0&1
\end{bmatrix}
\begin{bmatrix}
1,78\\
-0,68\\
2,83\\
1
\end{bmatrix}
\]

Resultado:

\[
P'=
\begin{bmatrix}
1,63\\
-0,68\\
2,83\\
1
\end{bmatrix}
\]

Portanto, o ponto passou de:

\[
P=(1,78;\,-0,68;\,2,83)
\]

Para:

\[
P'=(1,63;\,-0,68;\,2,83)
\]

O resultado matemático corresponde ao deslocamento efetivamente realizado no Blender.

## 6. Conceitos matemáticos envolvidos

As transformações geométricas modificam diferentes características dos objetos tridimensionais:

- **Translação:** altera a posição de um objeto, adicionando deslocamentos às suas coordenadas.
- **Rotação:** modifica a orientação de um objeto em torno de um eixo ou ponto de referência.
- **Escala:** modifica as dimensões de um objeto, aumentando ou diminuindo suas proporções.

Um ponto local representa uma posição em relação ao sistema de coordenadas do próprio objeto. Já as coordenadas globais representam sua posição em relação ao sistema de coordenadas da cena.

As matrizes homogêneas 4×4 permitem representar translações, rotações e escalas por meio de operações matriciais.

A ordem das transformações também é importante, pois a composição de matrizes geralmente não é comutativa:

\[
T\cdot R \neq R\cdot T
\]

Isso significa que aplicar primeiro uma translação e depois uma rotação pode produzir um resultado diferente de aplicar primeiro a rotação e depois a translação.

## 7. Conclusão

A Etapa 05 permitiu demonstrar, diretamente no modelo tridimensional da estação de trabalho, a aplicação de translação, rotação e escala.

As operações foram realizadas em componentes identificáveis do projeto, com registro dos valores iniciais e finais e verificação visual dos resultados.

O exemplo da translação do mouse também permitiu relacionar a manipulação do modelo no Blender aos conceitos de matrizes homogêneas estudados em Álgebra Linear, demonstrando a correspondência entre o cálculo matemático e a transformação aplicada no ambiente tridimensional.

## 8. Evidências

As evidências visuais das transformações realizadas estão disponíveis no diretório `evidencias/etapa5/`:

- `visao-geral.png`: visão geral do modelo tridimensional.
- `translacao-rotacao.png`: registro das transformações de translação e rotação.
- `escala-mouse.png`: registro da escala aplicada ao mouse.