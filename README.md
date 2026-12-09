# Computador e estação de trabalho 3D

Projeto acadêmico da disciplina de Computação Gráfica do curso de Engenharia da Computação com IA da UNI-CET, sob orientação do professor Dr. Gilberto Jr. A equipe produzirá uma estação de trabalho tridimensional no Blender e documentará as técnicas utilizadas.

## Escopo planejado

A cena terá mesa, gabinete, monitor, teclado e mouse modelados pela equipe. O movimento planejado é o deslocamento do mouse sobre a mesa, com retorno à posição inicial, em uma animação curta de aproximadamente 12 segundos. Formas, medidas, materiais e configurações finais serão registrados depois de realizados no Blender.

Os produtos previstos pelo enunciado são o arquivo `.blend`, imagens renderizadas, capturas do processo, animação curta, artigo científico e demonstração do projeto.

## Ferramentas

- Blender 5.3: o arquivo principal foi salvo no 5.3.0 a partir da etapa 05 e no 5.3.1 a partir da etapa 08. Use uma versão 5.3 ou posterior compatível para abrir e editar o `.blend`.
- Git e GitHub: histórico e revisão das entregas.
- Git LFS: armazenamento do arquivo `.blend`.
- Notion: [instruções das etapas e critérios de aceite](https://app.notion.com/p/42ee84185835801ba662d0199ee50b36).

## Estrutura do repositório

| Caminho | Finalidade |
| --- | --- |
| `projeto/` | Arquivo principal `estacao_trabalho.blend` |
| `evidencias/` | Capturas do processo de desenvolvimento |
| `renders/` | Imagens finais e vídeo da animação |
| `artigo/` | Artigo científico e figuras necessárias |

As pastas contêm inicialmente arquivos `.gitkeep` para que existam no Git antes dos produtos finais.

## Como obter e abrir o projeto

Instale Git, Git LFS e uma versão compatível do Blender. Em um terminal, execute:

```bash
git lfs install
git clone https://github.com/caioarthur08-pre51/Computador-e-esta-o-de-trabalho-3D.git
cd Computador-e-esta-o-de-trabalho-3D
git lfs pull
```

Depois que o arquivo for criado, abra `projeto/estacao_trabalho.blend` no Blender. Se aparecer apenas um pequeno texto começando por `version https://git-lfs.github.com/spec/v1`, o arquivo completo ainda não foi obtido; instale o Git LFS e execute `git lfs pull` na pasta do repositório.

## Fluxo de colaboração

1. Atualize a `main` e crie uma branch para uma entrega verificável.
2. Faça as alterações e registre capturas ou renders que permitam a revisão.
3. Salve e feche o Blender antes de trocar de branch; somente uma branch deve alterar o `.blend` principal por vez.
4. Faça commit, push e abra um pull request informando a etapa do Notion, os arquivos alterados, as evidências e como testar.
5. O revisor baixa a branch do PR e abre o `.blend` localmente. O diff do GitHub não substitui essa verificação de um arquivo binário.
6. Após aprovação e merge, a etapa seguinte começa da `main` atualizada.

## Estado atual do projeto

A estação de trabalho tridimensional contém mesa, gabinete, monitor, teclado e mouse. As transformações, os materiais, duas câmeras, duas fontes de luz e uma animação de 12 segundos do mouse estão configurados no arquivo principal. As imagens finais e o vídeo da animação estão em `renders/`.

### Técnicas implementadas

- Modelagem a partir de cubos, cilindros e esfera UV.
- Transformações geométricas de translação, rotação e escala.
- Edição de malha com Inset Faces e extrusão.
- Modificadores Array para distribuição das teclas.
- Suavização de superfície com Shade Smooth.
- Parenting entre o corpo e a roda de rolagem do mouse.
- Organização dos objetos em seis coleções.
- Sete materiais configurados com Principled BSDF.
- Câmera principal e duas luzes do tipo Area, com comparação visual da iluminação.
- Câmera de detalhe (`CAM_Detalhe`) para o enquadramento aproximado do teclado e do mouse.
- Animação por keyframes: translação do mouse em X (quadros 1, 145 e 288, 24 fps, 12 s), com interpolação Bézier.
- Renderização com EEVEE: imagens finais em PNG e vídeo MP4 (H.264).

### Documentação das etapas

A pasta `docs/` contém o registro técnico das etapas 05 a 10 (`etapa5_transformacoes.md` a `etapa10_verificacao.md`).

### Arquivo principal

`projeto/estacao_trabalho.blend`

### Evidências do desenvolvimento

- `evidencias/etapa_02/` — fundamentação e experimentos práticos.
- `evidencias/etapa_04/` — processo de modelagem tridimensional.
- `evidencias/etapa5/` — valores e capturas das transformações.
- `evidencias/etapa6/` — configuração de material representativo.
- `evidencias/etapa7/` — prévias renderizadas com as luzes ligadas e desligadas.
- `evidencias/etapa8/` — curva e posições da animação do mouse.
- `evidencias/etapa9/` — registro das configurações de renderização.
- `evidencias/etapa10/` — verificação do projeto completo e matriz de evidências.

### Próximas etapas

Artigo científico e apresentação/defesa, conforme as próximas etapas do Notion.

Cada nova versão do arquivo .blend deverá ser revisada localmente no Blender antes de ser integrada à main.

O detalhamento e o estado das 12 etapas ficam na [página do projeto no Notion](https://app.notion.com/p/42ee84185835801ba662d0199ee50b36), para evitar listas divergentes neste README.

Este projeto tem finalidade acadêmica e demonstrativa; não representa um computador funcional.
