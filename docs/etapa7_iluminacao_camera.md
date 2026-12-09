# ETAPA 07 — Iluminação, câmera e composição

Foi utilizada uma ferramenta de Inteligência Artificial generativa (ChatGPT) como apoio durante o desenvolvimento desta etapa para auxiliar na compreensão dos recursos de câmera e iluminação do Blender e na organização da documentação.

## 1. Objetivo

Esta etapa teve como objetivo configurar a câmera e a iluminação da estação de trabalho 3D, melhorando a visualização dos objetos e demonstrando como diferentes fontes de luz e enquadramentos influenciam a composição visual.

Também foram realizados testes com as fontes de iluminação ativadas e desativadas, permitindo observar suas contribuições individuais para o resultado final.

## 2. Configuração da câmera

Foi utilizada a câmera `CAM_Principal`, posicionada em perspectiva oblíqua e elevada para enquadrar os cinco elementos principais da estação de trabalho: mesa, gabinete, monitor, teclado e mouse. Esse ângulo deixa visíveis as teclas e a profundidade dos objetos.

**Configurações da câmera:**

| Parâmetro | Valor |
|---|---|
| Nome | CAM_Principal |
| Posição X | 6,0 |
| Posição Y | -9,5 |
| Posição Z | 6,0 |
| Rotação X | 71,1° |
| Rotação Y | 0° |
| Rotação Z | 32,3° |
| Comprimento focal | 34 mm |

O comprimento focal foi ajustado para 34 mm. A câmera mantém a mesa inteira dentro do quadro, inclusive os quatro pés, com margem em torno da cena e visão clara do teclado.

## 3. Configuração da iluminação

Foram adicionadas duas fontes de iluminação do tipo Área (Area Light), com diferentes potências e posicionamentos.

### 3.1. Luz principal

A luz principal foi configurada para fornecer a iluminação predominante da cena, contribuindo para a visualização dos objetos e de suas características superficiais.

**Configurações:**

| Parâmetro | Valor |
|---|---|
| Nome | LUZ_Principal_Area |
| Tipo | Area |
| Posição X | -0,449 |
| Posição Y | -2,489 |
| Posição Z | 7,968 |
| Rotação X | 25° |
| Rotação Y | 0° |
| Rotação Z | 0° |
| Potência | 1.500 W |
| Formato | Square |
| Tamanho | 4 m |

### 3.2. Luz secundária

A luz secundária foi adicionada como iluminação complementar, auxiliando na visualização das regiões que recebiam menos iluminação da fonte principal.

**Configurações:**

| Parâmetro | Valor |
|---|---|
| Nome | LUZ_Secundaria_Area |
| Tipo | Area |
| Posição X | 0,169 |
| Posição Y | 1,584 |
| Posição Z | 5,993 |
| Rotação X | 20° |
| Rotação Y | 0° |
| Rotação Z | 0° |
| Potência | 500 W |
| Formato | Square |
| Tamanho | 4 m |

## 4. Testes e comparação da iluminação

Foram realizados três testes para analisar o comportamento das fontes luminosas e suas contribuições para a composição.

**Teste 1 — Sem iluminação principal**

A luz principal foi desativada, mantendo a luz secundária ligada. O gabinete e a frente do teclado ficaram mais escuros, enquanto o tampo e as partes voltadas para a luz complementar continuaram visíveis.

**Teste 2 — Sem iluminação secundária**

A luz secundária foi desativada, mantendo a luz principal ligada. A frente dos objetos ficou mais clara, mas as superfícies laterais e as regiões sob a mesa permaneceram mais escuras.

**Teste 3 — Iluminação completa**

As duas fontes de iluminação foram ativadas simultaneamente. A luz complementar suavizou as áreas escuras sem apagar todas as sombras; essa configuração ficou salva no arquivo principal.

As comparações permitiram observar as diferenças na distribuição da iluminação e na aparência dos objetos conforme a fonte luminosa utilizada.

## 5. Relação entre iluminação e materiais

A iluminação influencia diretamente a aparência dos materiais presentes na estação de trabalho, interferindo na percepção de cores, reflexos, sombras e volumes.

Superfícies com maior rugosidade apresentam reflexos mais difusos, enquanto materiais com menor rugosidade podem apresentar reflexos mais definidos.

A utilização de duas fontes de iluminação com potências diferentes permite complementar a iluminação da cena e melhorar a visualização dos componentes sem depender exclusivamente de uma única fonte luminosa.

## 6. Organização da cena

A câmera e as duas fontes de iluminação foram organizadas na coleção `06_Luzes_Camera`, mantendo os elementos responsáveis pela composição visual agrupados e separados dos demais componentes do projeto.

Os seguintes objetos foram adicionados à coleção:

- `CAM_Principal`
- `LUZ_Principal_Area`
- `LUZ_Secundaria_Area`

## 7. Evidências

As prévias renderizadas dos testes de iluminação foram armazenadas na pasta `evidencias/etapa7`. Foram produzidas com a mesma câmera e resolução de prévia de 960 × 540 pixels para permitir comparação direta; o arquivo `.blend` conserva a configuração de 1920 × 1080 pixels para as etapas de renderização final.

Os arquivos registram as seguintes configurações:

- `iluminacao-sem-principal.png`: luz principal desligada e luz secundária ligada.
- `iluminacao-sem-secundaria.png`: luz principal ligada e luz secundária desligada.
- `iluminacao-completa.png`: ambas as fontes de iluminação ligadas.

As imagens permitem comparar visualmente os resultados obtidos em cada configuração.

## 8. Resultado final

A câmera principal foi configurada com comprimento focal de 34 mm e enquadramento oblíquo dos cinco elementos principais da estação de trabalho.

Foram adicionadas duas fontes de iluminação do tipo Área, com potências de 1.500 W e 500 W, respectivamente.

Também foram realizados testes individuais e conjuntos das fontes luminosas, permitindo observar suas contribuições para a composição final.

## 9. Conclusão

A realização desta etapa permitiu aplicar os conceitos de iluminação e composição de câmera em uma cena tridimensional.

A configuração da câmera possibilitou enquadrar os principais componentes da estação de trabalho, enquanto as duas fontes de iluminação contribuíram para a distribuição da luz e a percepção dos materiais e volumes.

Os testes realizados demonstraram como a ativação e desativação das fontes luminosas altera a aparência da cena, permitindo compreender a relação entre iluminação, materiais, reflexos e sombras.
