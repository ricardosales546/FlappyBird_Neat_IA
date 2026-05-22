# 🐦 Flappy Bird AI — Ensinando uma Máquina a Jogar!

Olá! 👋 Bem-vindo ao meu projeto. 

Neste repositório, eu recriei o clássico **Flappy Bird** usando Python e a biblioteca **Pygame**. Mas eu não queria apenas jogar... eu queria ver se conseguia ensinar o computador a jogar por mim! 

Para isso, integrei o jogo com uma Inteligência Artificial baseada no algoritmo **NEAT** (*NeuroEvolution of Augmenting Topologies*). O resultado? Uma simulação incrível onde os pássaros aprendem a desviar dos canos sozinhos, evoluindo a cada geração como se fosse seleção natural.

---

## 📸 Olha a minha IA em ação!

Aqui está um trechinho do treinamento rodando na minha máquina. Dá para ver como eles começam meio perdidos na Geração 0 e, com o tempo, vão ficando quase imbatíveis!

![Gameplay da IA](assets/gameplay.gif)

*Legenda: 100 pássaros tentando sobreviver simultaneamente. Apenas os melhores passam seus "genes" adiante.*

---

## 🧠 Como eu fiz a IA aprender?

A lógica por trás do algoritmo NEAT é fascinante. Eu configurei o sistema para funcionar assim:

### 1. O que o pássaro "enxerga" (Inputs)
A cada milissegundo do jogo, eu passo 3 informações para o cérebro (rede neural) do pássaro:
* A altura atual dele na tela.
* A distância exata para o cano de cima.
* A distância exata para o cano de baixo.

### 2. A Decisão (Output)
Com base nessas 3 informações, a rede neural processa os dados e me devolve um número. Se esse número for **maior que 0.5**, o pássaro bate as asas (pula!). Se for menor, ele simplesmente cai pela gravidade.

### 3. O Sistema de Recompensas (Fitness)
Para a evolução acontecer, eu precisei criar um sistema de pontuação para dizer à IA quem foi bem e quem foi mal:
* **Ganhou 0.1 pontos:** Só por continuar vivo a cada frame.
* **Ganhou 5.0 pontos:** Cada vez que passou por um cano com sucesso.
* **Perdeu 1.0 ponto:** Bateu no cano ou caiu no chão (Punição pesada!).

Os pássaros que acumulam mais pontos são escolhidos para gerar a próxima geração.

---

## 🛠️ O que eu usei para construir isso

* **[Python 3.13+](https://www.python.org/)** — A base de tudo.
* **[Pygame 2.6.1](https://www.pygame.org/)** — Para desenhar os gráficos, a física do pulo e as colisões perfeitas por pixel (usando máscaras).
* **[NEAT-Python](https://neat-python.readthedocs.io/)** — A biblioteca mágica que cuidou de toda a genética e evolução das redes neurais.

---

## 🚀 Quer rodar na sua máquina?

Se você quiser ver o treinamento acontecendo ao vivo, é super fácil de testar.

### Pré-requisitos
Você só precisa ter o Python instalado. Depois, abra o seu terminal e instale as duas bibliotecas que eu usei:
```bash
pip install pygame neat-python
