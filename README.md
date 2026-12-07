# Computador e estação de trabalho 3D

Projeto acadêmico da disciplina de Computação Gráfica do curso de Engenharia da Computação com IA da UNI-CET, sob orientação do professor Dr. Gilberto Jr. A equipe produzirá uma estação de trabalho tridimensional no Blender e documentará as técnicas utilizadas.

## Escopo planejado

A cena terá mesa, gabinete, monitor, teclado e mouse modelados pela equipe. O movimento planejado é o deslocamento do mouse sobre a mesa, com retorno à posição inicial, em uma animação curta de aproximadamente 12 segundos. Formas, medidas, materiais e configurações finais serão registrados depois de realizados no Blender.

Os produtos previstos pelo enunciado são o arquivo `.blend`, imagens renderizadas, capturas do processo, animação curta, artigo científico e demonstração do projeto.

## Ferramentas

- Blender 4.5 LTS: versão indicada para iniciar o projeto; atualizar este registro se a equipe usar outra versão.
- Git e GitHub: histórico e revisão das entregas.
- Git LFS: armazenamento do arquivo `.blend`.
- Notion: [instruções das etapas e critérios de aceite](https://app.notion.com/p/42ee84185835801ba662d0199ee50b36).

## Estrutura do repositório

| Caminho | Finalidade |
| --- | --- |
| `projeto/` | Arquivo principal `estacao_trabalho.blend` |
| `evidencias/` | Capturas do processo de desenvolvimento |
| `renders/` | Imagens finais e, se couber, vídeo da animação |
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

## Etapas de desenvolvimento

- [x] Etapa 01 — Planejamento e definição do escopo.
- [x] Etapa 02 — Fundamentação teórica.
- [x] Etapa 03 — Arquivo base, organização e colaboração.
- [x] Etapa 04 — Modelagem dos cinco objetos principais.
- [ ] Transformações geométricas e registro matemático final.
- [ ] Materiais e texturas.
- [ ] Iluminação e câmera.
- [ ] Animação.
- [ ] Renderização e testes.
- [ ] Artigo científico e apresentação.

## Estado atual do projeto

A estação de trabalho tridimensional encontra-se modelada, contendo mesa, gabinete, monitor, teclado e mouse.

### Técnicas implementadas

- Modelagem a partir de cubos, cilindros e esfera UV.
- Transformações geométricas de translação, rotação e escala.
- Edição de malha com Inset Faces e extrusão.
- Modificadores Array para distribuição das teclas.
- Suavização de superfície com Shade Smooth.
- Parenting entre o corpo e a roda de rolagem do mouse.
- Organização dos objetos em seis coleções.

### Arquivo principal

`projeto/estacao_trabalho.blend`

### Evidências do desenvolvimento

- `evidencias/etapa_02/` — fundamentação e experimentos práticos.
- `evidencias/etapa_04/` — processo de modelagem tridimensional.

### Próximas etapas

Conferência das transformações geométricas, configuração dos materiais, iluminação, câmera, animação e renderização.

O arquivo deverá ser revisado localmente no Blender antes da integração definitiva à branch main.

O detalhamento das atividades e das responsabilidades individuais será mantido no Notion da equipe.
O detalhamento e o estado das 12 etapas ficam na [página do projeto no Notion](https://app.notion.com/p/42ee84185835801ba662d0199ee50b36), para evitar listas divergentes neste README.

Este projeto tem finalidade acadêmica e demonstrativa; não representa um computador funcional.
