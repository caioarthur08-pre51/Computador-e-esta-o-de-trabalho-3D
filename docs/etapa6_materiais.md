\# ETAPA 06 — Materiais e Caracterização Visual



\## Declaração de uso de Inteligência Artificial



Foi utilizada uma ferramenta de Inteligência Artificial generativa (ChatGPT) como apoio durante o desenvolvimento desta etapa, principalmente para auxiliar na organização da documentação técnica e na compreensão dos parâmetros de materiais do Blender.



\## 1. Objetivo



A Etapa 06 tem como objetivo aplicar materiais aos componentes da estação de trabalho 3D, diferenciando visualmente suas superfícies e demonstrando como os parâmetros dos materiais influenciam sua aparência quando submetidos à iluminação.



Foram utilizados materiais configurados no Blender por meio do shader Principled BSDF, permitindo controlar propriedades como cor base, rugosidade (Roughness) e metalicidade (Metallic).



\## 2. Materiais utilizados



Foram criados e atribuídos materiais aos componentes do modelo, conforme suas características visuais:



| Material | Objetos | Cor base | Roughness | Metallic |

|---|---|---|---:|---:|

| MAT\_Madeira\_Tampo | Tampo da mesa | #69452F | 0.65 | 0.00 |

| MAT\_Grafite\_Gabinete | Corpo e painel frontal do gabinete | #343A40 | 0.72 | 0.15 |

| MAT\_Cinza\_Carcacas | Monitor, teclado e mouse | #596B7A | 0.58 | 0.20 |

| MAT\_Tela\_Escura | Tela do monitor | #101820 | 0.22 | 0.05 |

| MAT\_Metal\_Grades | Grades do gabinete | #68717A | 0.40 | 0.65 |

| MAT\_Metal\_Mesa | Pés da mesa | #414A53 | 0.48 | 0.70 |

| MAT\_Azul\_Botao | Botão de energia do gabinete | #247BA0 | 0.35 | 0.10 |



Os materiais foram reutilizados em componentes com características semelhantes, evitando configurações desnecessariamente repetidas.



\## 3. Configuração dos materiais



Os materiais foram configurados por meio do shader Principled BSDF, utilizando os seguintes parâmetros:



\- \*\*Base Color:\*\* define a cor base do material.

\- \*\*Roughness:\*\* controla a rugosidade da superfície e influencia a distribuição dos reflexos. Valores menores produzem reflexos mais definidos, enquanto valores maiores deixam a superfície mais fosca.

\- \*\*Metallic:\*\* controla o comportamento metálico da superfície, diferenciando materiais metálicos de materiais não metálicos.



A propriedade Alpha foi mantida em 1.00, preservando a opacidade dos componentes. Não foram utilizadas texturas externas ou mapas de imagem.



\## 4. Comparação de Roughness



Para observar a influência da rugosidade, foi realizado um teste temporário no material MAT\_Madeira\_Tampo, aplicado ao tampo da mesa.



Inicialmente, o valor de Roughness foi reduzido de 0.65 para 0.10. Com essa alteração, a superfície apresentou reflexos mais intensos e definidos.



Em seguida, o valor foi restaurado para 0.65. Nessa configuração, os reflexos ficaram mais suaves e dispersos, proporcionando uma aparência mais fosca.



O valor final de 0.65 foi escolhido por representar melhor o acabamento desejado para a superfície de madeira, evitando reflexos excessivos.



\## 5. Resultado visual



Após a aplicação dos materiais, os componentes da estação de trabalho passaram a apresentar diferenciação visual de acordo com suas características.



O tampo recebeu acabamento amadeirado, o gabinete recebeu tonalidade grafite, as carcaças dos periféricos receberam acabamento cinza-azulado e a tela recebeu uma tonalidade escura.



As grades e os pés da mesa receberam materiais com maior valor de Metallic, enquanto o botão de energia recebeu uma tonalidade azul para destacá-lo dos demais componentes.



A aparência final foi verificada utilizando o modo Material Preview do Blender.



\## 6. Considerações finais



A Etapa 06 permitiu aplicar e configurar materiais nos componentes da estação de trabalho, explorando propriedades fundamentais da caracterização visual de superfícies.



Foi possível observar que a aparência final de um material não depende exclusivamente de sua cor base, pois também é influenciada pela rugosidade, pela metalicidade e pelas condições de iluminação da cena.



O teste de Roughness demonstrou como diferentes valores alteram a intensidade e a definição dos reflexos, permitindo selecionar uma configuração visual adequada para o modelo.



Dessa forma, os materiais foram aplicados e verificados, contribuindo para uma representação tridimensional mais organizada e visualmente diferenciada.

