# 🔐 CriptoPoly: O Jogo da Chave Pública (RSA)

> Um *Serious Game* de tabuleiro físico desenvolvido para ensinar os fundamentos matemáticos e práticos da criptografia assimétrica (**algoritmo RSA**) de forma ativa, estratégica e dinâmica.

---

##  Sobre o Projeto

O **CriptoPoly** adapta a dinâmica clássica de conquista e gerenciamento de propriedades do *Banco Imobiliário* para o universo da Segurança da Informação. Em vez de comprar terrenos comuns, os jogadores atuam como arquitetos de cibersegurança que adquirem infraestruturas digitais (**Blog, Fórum, Rede Social, Loja Virtual, Banco Digital e Nuvem Gov**) e precisam blindá-las gerando chaves criptográficas reais a partir de números primos secretos.

O principal diferencial pedagógico do projeto é **evitar a mecânica de perguntas e respostas (quiz)**: toda a matemática do RSA — fatoração de inteiros, Função Totiente de Euler $\phi(N)$, derivação de chaves pública/privada e exponenciação modular — está integrada diretamente nas regras de ataque, defesa e transação do jogo.

---

##  Conceitos de Criptografia RSA Trabalhados

Ao longo de uma única volta no tabuleiro, os jogadores vivenciam o ciclo completo do algoritmo RSA dividido em **3 níveis de dificuldade**:

| Cor / Nível | Propriedades | Conceito Matemático Aplicado | Mecânica no Jogo |
| :--- | :--- | :--- | :--- |
| **Marrom (Nível 1)** | Blog, Fórum | **Módulo Público:** $N = p \times q$ e dificuldade da fatoração. | O dono esconde 2 primos ($p, q$) e divulga apenas $N$. O invasor tem 15s para fatorar $N$. |
| **Azul (Nível 2)** | Rede Social, Loja Virtual | **Função Totiente e Chaves:** $\phi(N) = (p-1)(q-1)$ e $(e \times d) \bmod \phi(N) = 1$. | O dono fabrica a Chave Pública $(e, N)$ e esconde a Chave Privada $d$. Para invadir, o oponente precisa derivar $d$. |
| **Vermelho (Nível 3)** | Banco Digital, Nuvem Gov | **Cifragem e Decifragem:** $C = M^e \bmod N$ e $M = C^d \bmod N$. | Visitantes cifram uma senha secreta $M$ com a Chave Pública do dono para ganhar 50% de desconto na taxa. |

---

##  Componentes do Jogo Físico

* **1 Tabuleiro Físico (12 casas):** Contendo início, 6 servidores coloridos, 2 casas de *Ataque & Defesa*, *Rede Livre*, *Vá para Sandbox* e *Sandbox (Quarentena)*, além das áreas centrais de *Banco*, *Gerador de Primos* e *Cartas Ataque & Defesa*.
* **Gerador de Primos (12 fichas):** Números primos estratégicos (`3, 3, 3, 5, 5, 5, 7, 7, 7, 11, 11, 13`) manipulados em segredo pelos jogadores.
* **6 Cartas de Propriedade (Títulos de Posse):** Contendo as fórmulas de cada nível e campos preenchíveis para cálculo ao vivo durante a partida.
* **Moeda do Jogo (Bits):** Cédulas de `5`, `10`, `20` e `50 Bits` (cada jogador inicia com `100 Bits` e `3 fichas de primos`).
* **Baralho de Ataque & Defesa:** Cartas de eventos reais de cibersegurança (ex.: *Computador Quântico*, *Vazamento de Dados*, *Atualização de Chave* e *Firewall*).
* **1 Dado (D6) e Peões** para 2 a 4 jogadores.

---

## Resumo das Regras

1. **Preparação:** Cada jogador recebe **100 Bits** e puxa **3 fichas de primos** às cegas do *Gerador de Primos* (mantendo-as ocultas na mão).
2. **Compra e Blindagem:** Ao cair em um servidor sem dono e comprá-lo, o jogador escolhe **2 primos** da mão ($p$ e $q$), coloca-os virados para baixo sobre a carta da propriedade e calcula publicamente o módulo $N = p \times q$ (e os demais parâmetros nos níveis Azul e Vermelho).
3. **Aluguel ou Invasão:** Ao cair no servidor de um oponente, o jogador pode pagar o aluguel da faixa (**20 Bits** no Marrom, **40 Bits** no Azul e **80 Bits** no Vermelho) ou iniciar um **Ataque de Quebra de Chave (15 segundos)**:
   * **Sucesso:** Não paga aluguel e destranca o servidor (os primos do dono voltam ao monte central).
   * **Falha / Tempo Esgotado:** Paga o aluguel e é enviado para a **Sandbox** (perde 1 rodada ou paga 20 Bits para sair).
4. **Passando pelo Início:** Ao completar uma volta no tabuleiro, o jogador recebe **+50 Bits** e puxa **+1 ficha de primo** do monte central.

---

##  Estrutura do Repositório

```text
├── docs/
│   ├── GDD_CriptoPoly.pdf          # Game Design Document completo
│   └── Folha_de_Cola_RSA.pdf       # Tabela de referência rápida para mesa
├── midia/
│   ├── tabuleiro.jpg               # Foto do protótipo físico construído
│   ├── cartas_propriedade.jpg      # Fotos das cartas de Nível 1, 2 e 3
│   └── playtest_colegas.jpg        # Registro dos testes realizados em sala
└── README.md                       # Documentação principal do projeto
```

---

##  Resultados das Jogadas

Durante os testes realizados com colegas da turma, observamos dois comportamentos centrais que validaram o design educacional do jogo:
* **Percepção prática do tamanho da chave:** Chaves geradas com primos pequenos (como $p=3, q=5 \rightarrow N=15$) eram fatoradas em poucos segundos pelos oponentes, enquanto chaves com primos maiores ($p=7, q=11 \rightarrow N=77$ ou $p=11, q=13 \rightarrow N=143$) resistiam aos ataques de 15 segundos, demonstrando na prática por que o RSA real exige números primos de centenas de dígitos.
* **Engajamento com as fórmulas:** A divisão em 3 níveis permitiu que jogadores sem domínio prévio do algoritmo compreendessem progressivamente a diferença entre Chave Pública $(e, N)$ e Chave Privada $(d)$.

---

##  Autoras
Ana Paula Maia Bezerra e Rafaela Oliveira de Lima

Projeto desenvolvido para a disciplina de ** Resolução discreta de Problemas ** (Prof. Pedro Girotto).
