Welcome to the Nothing's About to Happen to Me wiki!

# Documentação: Jogo Nothing's About to Happen to Me

# 1. Visão Geral
Tecnologia Utilizada:
 Python + Pygame 

Descrição: 
 Criação inspirada nos jogos Milk inside a bag of milk inside a bag of milk e Milk outside a bag of milk outside a bag of milk, utilizando a biblioteca Pygame para renderização gráfica e lógica de jogo.

Objetivo:  
 Levar o jogador a pensar sobre a vida e suas decisões.

# 2. Descrição Detalhada do Projeto

Até onde a solidão leva o ser humano?

As vezes quando se está a beira do colapso, a melhor decisão é procurar ajuda. Mesmo sendo difícil, saiba que você não precisa passar por isso sozinho(a), às vezes, o que você mais precisa é de um companheiro de quatro patas.

# 2.1 Funcionalidades Principais

**Contação de histórias**

* Exibição de caixas de mensagens 
* Artes dos personagens e cenário
* Inicio da trama

**Desenvolvimento da história**

* Sons durante o desenvolvimento da história 

**Áudio e efeitos sonoros:**

* Conversas
* Som da pausa
* Som ambiente


**Interface Gráfica:**

* Iniciar jogo
* Sair

# 2.2 Arquitetura do Código

```
Adventure_cat/
│
├── main.py
├── config.py
│
├── estados/
│   ├── menu.py        
│   ├── historia.py
│   └── exploracao.py
│
└── utils/
    └── texto.py

```

    
# 3. Etapas de Entrega (Cronograma Detalhado): 

**Etapa 1 (Mês 1):**

* Inicio das artes dos principais personagens e história.
* Protótipo Básico (criação da interface).
* Estrutura inicial do projeto.

**Etapa 2 (Mês 2):**

* Sistema de histórias.
* Detecção de erros.

**Etapa 3 (Mês 3):**

* Organização do Esteregg.
* Efeitos sonoros.

**Etapa 4 (Mês 4):**

* Continuação das artes e aprimorar os esboços.
* inicio da história final.
* Checar a trilha sonora do jogo.

**Etapa 5 (Mês 5):**

* Inspeção de erros ou bugs presentes no jogo.
* Finalizar esboços com a arte definitiva dos personagens principais.

**Etapa 6 (Mês 6):**

* Entrega da documentação completa.
* Testes finais e entrega do jogo.


# 4. Requisitos técnicos

***Linguagem & Bibliotecas***

* Python 3.10+

* Pygame – para renderizar gráficos e capturar eventos de input


***Dependências (instaláveis com pip)***
```
pip install pygame 
```
  # 4.1 Exemplo de dependências (requirements.txt)
* pygame>=2.1.0