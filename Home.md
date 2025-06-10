Welcome to the Nonogram-Cats wiki!

[# Documentação: Jogo Nonogram Cats](https://github.com/tistokkiinfoweb/Nonogram-Cats/wiki/Home/_edit)

# 1. Visão Geral
Tecnologia Utilizada:
 Python + Pygame + Numpy

Descrição: 
 Criação inspirada no jogo Meow Tower, utilizando a biblioteca Pygame e Numpy para renderização gráfica e lógica de jogo.

Objetivo: 
 Revelar imagens ocultas e contar histórias.

# 2. Descrição Detalhada do Projeto

O que são Nonogramas?

 Nonogramas são desafios de quebra-cabeça lógicos, que consistem em preencher células de uma grade, criando uma imagem oculta, usando números como pistas. A resolução de nonogramas pode ser uma forma divertida e desafiadora de desenvolver habilidades de raciocínio lógico, atenção aos detalhes e paciência. 

Curiosidade: 
Os nonogramas foram criados por Non Ishida, uma editora gráfica japonesa, em 1988. 

# 2.1 Funcionalidades Principais

**Resolução de Nonogramas**

* Exibição da grade do nonograma com dicas numéricas nas linhas e colunas
* Clique esquerdo para preencher
* Clique direito para marcar com "X"
* Validação da solução ao completar o puzzle

**puzzles de gatos**

* Cada puzzle resolvido revela um gato pixelado
* Sons de miado ao completar ou interagir com a grade
* Contagem de puzzles completados no lado superior direito

**Áudio e efeitos sonoros:**

* Clique
* Erro
* Sucesso
* Miados diferentes para puzzles resolvidos
* Som ambiente


**Interface Gráfica:**

* Iniciar jogo
* Sair
* Grade e botões (resetar/verificar)

# 2.2 Arquitetura do Código

```
Nonogram-Cats/
├── main.py              # Ponto de entrada (inicialização do jogo)
├── game.py              # Lógica principal (controle geral do jogo)
├── grid.py              # Gerenciamento da grade e validações
├── voice.py             # Comandos de voz e ativação
├── easteregg.py         # Lógica do Easter Egg
│
├── ui/
│   ├── render.py        # Renderização gráfica (Pygame)
│   ├── sounds.py        # Áudio (miado, efeitos especiais)
│
├── utils/
│   ├── loader.py        # Carregamento de puzzles (npy)
│
└── puzzles/
    ├── cat_1.npy        # Puzzle: imagem do gato 1
    ├── cat_2.npy
    └── ...
```

    
# 3. Etapas de Entrega (Cronograma Detalhado): 

**Etapa 1 (Mês 1):**

* Inicio das artes dos principais personagens e desafios.
* Protótipo Básico (criação da interface).
* Estrutura inicial do projeto.

**Etapa 2 (Mês 2):**

* Criação dos primeiros desafios Nonogramas.
* Sistema de grids e marcações do tabuleiro.
* Detecção de erros ao marcar o quadrado errado.
* Lógica de linhas completas.

**Etapa 3 (Mês 3):**

* Começar a fazer o comando de voz.
* Organização do Esteregg.
* Menu principal (pausa/game over).
* Efeitos sonoros.

**Etapa 4 (Mês 4):**

* Continuação das artes e aprimorar os esboços.
* inicio da história final.
* Checar a trilha sonora do jogo.

**Etapa 5 (Mês 5):**

* Inspeção de erros ou bugs presentes no jogo.
* Finalizar esboços com a arte definitiva dos nonogramas e gatos.

**Etapa 6 (Mês 6):**

* Entrega da documentação completa.
* Testes finais e entrega do jogo.


# 4. Requisitos técnicos

***Linguagem & Bibliotecas***

* Python 3.10+

* Pygame – para renderizar gráficos e capturar eventos de input

* NumPy – para manipular as grades dos puzzles como arrays

***Dependências (instaláveis com pip)***
```
pip install pygame numpy
```
  # 4.1 Exemplo de dependências (requirements.txt)
* pygame>=2.1.0
* numpy>=1.24


