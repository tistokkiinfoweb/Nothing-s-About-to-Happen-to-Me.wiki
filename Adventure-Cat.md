Welcome to the Adventure-Cat wiki!

# Documentação: Jogo Adventure Cat

# 1. Visão Geral
Tecnologia Utilizada:
 Python + Pygame 

Descrição: 
 Criação inspirada no jogo Nameless Cat, utilizando a biblioteca Pygame para renderização gráfica e lógica de jogo.

Objetivo:  
 Incentivar a adoção de animais de rua.

# 2. Descrição Detalhada do Projeto

O que são Nonogramas?

 Nonogramas são desafios de quebra-cabeça lógicos, que consistem em preencher células de uma grade, criando uma imagem oculta, usando números como pistas. A resolução de nonogramas pode ser uma forma divertida e desafiadora de desenvolver habilidades de raciocínio lógico, atenção aos detalhes e paciência. 

Curiosidade: 
Os nonogramas foram criados por Non Ishida, uma editora gráfica japonesa, em 1988. 

# 2.1 Funcionalidades Principais

**Contação de histórias**

* Exibição de caixas de mensagens 
* Artes dos personagens e cenário
* Clicar para pular a história
* Inicio da trama

**Desenvolvimento da história**

* Cada obstáculo passado, um item a coletar
* Sons ao completar ou movimentar

**Áudio e efeitos sonoros:**

* Pular
* Conversas
* Sucesso
* Som da pausa
* Som ambiente


**Interface Gráfica:**

* Iniciar jogo
* Sair
* Pausa

# 2.2 Arquitetura do Código

```
Adventure-Cat/
├── main.py              # Ponto de entrada (inicialização do jogo)
├── game.py              # Lógica principal (controle geral do jogo)
├── tela.py              # tela personalizada
├── voice.py             # Comandos de voz e ativação
├── easteregg.py         # Lógica do Easter Egg
│
├── ui/
│   ├── render.py        # Renderização gráfica (Pygame)
│   ├── sounds.py        # Áudio (miado, efeitos especiais)
│
├── utils/
   ├── loader.py        # Carregamento de obstáculos
```

    
# 3. Etapas de Entrega (Cronograma Detalhado): 

**Etapa 1 (Mês 1):**

* Inicio das artes dos principais personagens e desafios.
* Protótipo Básico (criação da interface).
* Estrutura inicial do projeto.

**Etapa 2 (Mês 2):**

* Criação dos obstáculos.
* Sistema de movimentação.
* Detecção de erros.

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
* Finalizar esboços com a arte definitiva dos personagens principais e animais.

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



