## Sumário:

- [1. Introdução](#1-introdução)
- [2. Spot Light](#2-spot-light)
  - [2.1 Conceito e Propriedades](#21-conceito-e-propriedades)
  - [2.2 Cenário 1 — Iluminação de Postes / Fachada](#22-cenário-1--iluminação-de-postes--fachada)
  - [2.3 Cenário 2 — Faróis do Veículo (Carro)](#23-cenário-2--faróis-do-veículo-carro)
- [3. Point Light](#3-point-light)
  - [3.1 Conceito e Propriedades](#31-conceito-e-propriedades)
  - [3.2 Cenário 1 — Iluminação Ambiente Neutra](#32-cenário-1--iluminação-ambiente-neutra)
  - [3.3 Cenário 2 — Iluminação Estilizada (Vermelho e Azul)](#33-cenário-2--iluminação-estilizada-vermelho-e-azul)
  - [3.4 Comparativo de Impacto Visual — Point Light](#34-comparativo-de-impacto-visual--point-light)
- [4. Directional Light](#4-directional-light)
  - [4.1 Conceito e Propriedades](#41-conceito-e-propriedades)
  - [4.2 Cenário 1 — Luz do Dia (Midday / Afternoon)](#42-cenário-1--luz-do-dia-midday--afternoon)
  - [4.3 Cenário 2 — Pôr do Sol (Sunset / Twilight)](#43-cenário-2--pôr-do-sol-sunset--twilight)
- [5. Matriz Comparativa de Luzes na Unity](#5-matriz-comparativa-de-luzes-na-unity)
- [6. Considerações Técnicas de Configuração](#6-considerações-técnicas-de-configuração)
- [7. Conclusão](#7-conclusão)

---

# Tipos de Iluminação na Unity

## 1. Introdução

A iluminação é um dos elementos fundamentais na criação de ambientes 3D. Na Unity, o sistema de iluminação permite controlar a visibilidade dos objetos, projetar sombras, destacar elementos da cena e construir a atmosfera narrativa do projeto.

Esta documentação analisa o comportamento de três tipos de luzes na Unity:

* **Spot Light** (Luz Direcionada)
* **Point Light** (Luz Ponto)
* **Directional Light** (Luz Direcional)

Para cada tipo de luz, foram configurados dois cenários de teste em um ambiente 3D de posto de gasolina e comércios urbanos, permitindo avaliar o impacto visual de propriedades como *Color*, *Intensity*, *Range*, *Position*, *Rotation*, *Shadow Type* e *Spot Angle*.

---

## 2. Spot Light

### 2.1 Conceito e Propriedades

A **Spot Light** emite luz a partir de um ponto no espaço em uma direção específica, projetando um cone de iluminação. Seu funcionamento é idêntico ao de um holofote, facho de carro ou lanterna.

**Principais Propriedades:**

| Propriedade | Função Técnica |
| :--- | :--- |
| **Type** | Define o formato de emissão como `Spot`. |
| **Color** | Cor do facho luminoso. |
| **Intensity** | Lux ou Lumens emitidos pela fonte de luz. |
| **Range** | Distância máxima em unidades do mundo onde o facho atinge. |
| **Spot Angle** | Abertura (em graus) do facho interno e externo do cone. |
| **Position / Rotation** | Define o ponto de origem e a orientação do vetor de direção do facho. |
| **Shadow Type** | Modos de renderização de sombra (`No Shadows`, `Hard Shadows`, `Soft Shadows`). |

---

### 2.2 Cenário 1 — Iluminação de Postes / Fachada

<img width="1093" height="503" alt="image" src="https://github.com/user-attachments/assets/92163d52-9f6b-4bfb-a484-774362cadf08" />

**Especificações da Luz:**

| Propriedade | Configuração |
| :--- | :--- |
| **Type** | Spot |
| **Color** | Amarelo Quente (`#FFFFCC`) |
| **Intensity** | 9900 |
| **Range** | 10 |
| **Spot Angle** | Inner: 21.8° / Outer: 30.0° |
| **Position (X, Y, Z)** | `8.48, 9.58, 17.35` |
| **Rotation (X, Y, Z)** | `90, 0, 0` |
| **Shadow Type** | Soft Shadows |

**Análise:**  
A Spot Light aponta perpendicularmente para o chão (`Rotation X: 90`), criando círculos luminosos focados no pavimento em frente aos estabelecimentos. Esse setup simula a iluminação vertical de lâmpadas de postes públicos.

---

### 2.3 Cenário 2 — Faróis do Veículo (Carro)

<img width="1092" height="489" alt="image" src="https://github.com/user-attachments/assets/a9cc0a6f-45de-404f-9928-3504391fa75f" />

**Especificações da Luz:**

| Propriedade | Configuração |
| :--- | :--- |
| **Type** | Spot |
| **Color** | Amarelo Suave (`#FFFF99`) |
| **Intensity** | 999 |
| **Range** | 10 |
| **Spot Angle** | Inner: 28.4° / Outer: 36.6° |
| **Position (X, Y, Z)** | `14.13, 0.75, 14.32` |
| **Rotation (X, Y, Z)** | `-4.4, -90, -90` |
| **Shadow Type** | Soft Shadows |

**Análise:**  
O ajuste de rotação projeta o facho quase horizontalmente, simulando faróis automotivos. A abertura maior do *Spot Angle* amplia a área visível do asfalto à frente do veículo.

---

## 3. Point Light

### 3.1 Conceito e Propriedades

A **Point Light** emite luz de forma omnidirecional (360 graus) a partir de uma coordenada central. Seu comportamento é similar ao de uma lâmpada incandescente ou fogueira.

**Principais Propriedades:**

| Propriedade | Função Técnica |
| :--- | :--- |
| **Type** | Define a luz como `Point`. |
| **Color** | Tonalidade emitida em todas as direções. |
| **Intensity** | Força da iluminação no ponto central. |
| **Range** | Raio da esfera de alcance da luz. |
| **Indirect Multiplier** | Multiplicador de rebatimento de luz indireta (Global Illumination). |
| **Position** | Ponto central de emissão da luz. |

---

### 3.2 Cenário 1 — Iluminação Ambiente Neutra

<img width="1094" height="500" alt="image" src="https://github.com/user-attachments/assets/a4f99e68-06c1-4663-90e3-7f525da9091b" />

**Especificações da Luz:**

| Propriedade | Configuração |
| :--- | :--- |
| **Type** | Point |
| **Color** | Branco (`#FFFFFF`) |
| **Intensity** | 100 |
| **Range** | 10 |
| **Indirect Multiplier** | 1.0 |
| **Position (X, Y, Z)** | `13.05, 5.84, 18.09` |
| **Rotation (X, Y, Z)** | `0, 89.36, 0` |
| **Scale (X, Y, Z)** | `1, 1, 1` *(Nota: Escala redefinida para evitar distorções)* |

**Análise:**  
A fonte omnidirecional branca espalha iluminação uniforme pela cobertura do posto e calçadas adjacentes, simulando a iluminação funcional de um estabelecimento à noite.

---

### 3.3 Cenário 2 — Iluminação Estilizada (Vermelho e Azul)

<img width="1100" height="504" alt="image" src="https://github.com/user-attachments/assets/0963de33-d4b9-497b-83ba-0c5754b9bffc" />

**Especificações das Luzes:**

| Propriedade | Configuração (Luz Esquerda) | Configuração (Luz Cobertura) |
| :--- | :--- | :--- |
| **Type** | Point | Point |
| **Color** | Vermelho (`#FF0000`) | Azul (`#0000FF`) |
| **Intensity** | 100 | 100 |
| **Range** | 10 | 10 |
| **Position (X, Y, Z)** | `13.05, 5.84, 18.09` | `8.48, 5.84, 18.09` |

**Análise:**  
Ao alterar a propriedade *Color* sem modificar o *Range* ou a *Intensity*, o cenário ganha um forte contraste estilizado. A luz vermelha destaca a arquitetura à esquerda, enquanto a azul define a zona de abastecimento.

---

### 3.4 Comparativo de Impacto Visual — Point Light

| Característica | Cenário 1 (Luz Neutra) | Cenário 2 (Luz Colorida) |
| :--- | :--- | :--- |
| **Temperatura da Cor** | Neutra / Fria (Branca) | Alta Saturação (Vermelho / Azul) |
| **Clima da Cena** | Funcional, realista, urbano | Dramático, estilizado, ambiente *cyberpunk* |
| **Foco de Atenção** | Visibilidade geral das estruturas | Separação visual de zonas por cor |

---

## 4. Directional Light

### 4.1 Conceito e Propriedades

A **Directional Light** simula uma fonte luminosa infinitamente distante (como o Sol ou a Lua). Todos os raios emitidos trafegam de forma paralela.

**Principais Propriedades:**

| Propriedade | Função Técnica |
| :--- | :--- |
| **Type** | Define a emissão paralela (`Directional`). |
| **Color** | Determina a tonalidade da iluminação global e da Skybox. |
| **Intensity** | Brilho do Sol/ambiente. |
| **Rotation** | **Propriedade crítica**: A rotação define o ângulo de incidência dos raios e o comprimento/direção das sombras. |
| **Position** | Irrelevante para o cálculo de iluminação. |

---

### 4.2 Cenário 1 — Luz do Dia (Midday / Afternoon)

<img width="1095" height="495" alt="image" src="https://github.com/user-attachments/assets/98148f3a-2ab7-4a42-a220-3a073122d313" />

**Especificações da Luz:**

| Propriedade | Configuração |
| :--- | :--- |
| **Type** | Directional |
| **Color** | Amarelo Claro (`#FFF5E0`) |
| **Intensity** | 1.2 |
| **Rotation (X, Y, Z)** | `50, -30, 0` |
| **Shadow Type** | Soft Shadows |

**Análise:**  
Com o eixo X em `50°`, a luz simula o sol do meio da tarde. A alta intensidade e a cor clara mantêm o ambiente bem iluminado, projetando sombras curtas e nítidas atrás das estruturas.

---

### 4.3 Cenário 2 — Pôr do Sol (Sunset / Twilight)

<img width="1100" height="489" alt="image" src="https://github.com/user-attachments/assets/c3e43a37-46ab-4dec-8484-2492537c0846" />

**Especificações da Luz:**

| Propriedade | Configuração |
| :--- | :--- |
| **Type** | Directional |
| **Color** | Laranja Dourado (`#FF8C42`) |
| **Intensity** | 0.7 |
| **Rotation (X, Y, Z)** | `12, -80, 0` |
| **Shadow Type** | Soft Shadows |

**Análise:**  
O ângulo rasante no eixo X (`12°`) faz os raios incidirem quase paralelos ao solo, gerando sombras bastante alongadas. A intensidade reduzida e a cor alaranjada alteram a tonalidade do ambiente para um cenário de entardecer.

---

## 5. Matriz Comparativa de Luzes na Unity

| Característica | Spot Light | Point Light | Directional Light |
| :--- | :--- | :--- | :--- |
| **Formato da Emissão** | Cone com ângulo configurável | Esfera 360° omnidirecional | Raios infinitos e paralelos |
| **Influência da Posição** | Alta (define origem do cone) | Alta (define centro da esfera) | Nenhuma (posição é irrelevante) |
| **Influência da Rotação** | Alta (muda direção do facho) | Baixa / Nula | Crítica (define o ângulo solar) |
| **Uso de Range** | Sim | Sim | Não |
| **Uso de Spot Angle** | Sim | Não | Não |
| **Casos de Uso Comuns** | Faróis, lanternas, holofotes | Lâmpadas, velas, fogueiras | Sol, Lua, iluminação global |

---

## 6. Considerações Técnicas de Configuração

* **Ajuste de Transform Scale:** Luzes pontuais e direcionadas não dependem da escala do Transform (`Scale X,Y,Z`). Manter a escala em `(1, 1, 1)` evita distorções nos gizmos de desenvolvimento na Unity Editor.
* **Vazamento de Luz (Light Bleeding):** Ao utilizar *Point Lights* de alta intensidade próximas a paredes delgadas, é necessário ativar **Soft Shadows** ou **Hard Shadows** na aba de propriedades da luz para evitar que a luz transpasse malhas sólidas.
* **Projeção de Faróis:** Para simular faróis com *Spot Light*, posicione o objeto levemente à frente da malha do veículo e rotacione o facho paralelo ao solo para evitar reflexos indesejados no capô.

---

## 7. Conclusão

Os testes práticos evidenciaram como cada tipo de luz atende a necessidades específicas no desenvolvimento de ambientes 3D:

1. A **Spot Light** oferece controle focal sobre regiões delimitadas através do facho e do *Spot Angle*.
2. A **Point Light** atua como fonte de iluminação local, permitindo definir a atmosfera de ambientes fechados ou áreas urbanas concentradas, onde a propriedade *Color* desempenha papel decisivo na composição visual.
3. A **Directional Light** rege a iluminação global da cena, onde pequenos ajustes no vetor de rotação alteram completamente o horário do dia e a linguagem visual do projeto.
