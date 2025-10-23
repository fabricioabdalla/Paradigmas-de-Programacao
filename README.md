# 🧾 Portfólio – Paradigmas de Programação (Java Básico)

**Autor:** Fabrício Abdalla Costa
**Disciplina:** Paradigmas de Programação – UCDB

Este portfólio reúne exercícios e exemplos práticos que abordam os principais conceitos da disciplina de Paradigmas de Programação, utilizando **Java** de forma simples e objetiva.
Os temas incluem: **Encapsulamento, Construtores, Herança, Polimorfismo, Vetores, Loops e Ordenação.**

---

## 🧠 1. Encapsulamento – Classe Pessoa

### 🔹 Descrição

Exemplo básico de encapsulamento com três atributos privados e seus respectivos métodos getters e setters.

```java
public class Pessoa {
    private String nome;
    private int idade;
    private String cidade;

    public Pessoa(String n, int i, String c) {
        nome = n;
        idade = i;
        cidade = c;
    }

    public String getNome() { return nome; }
    public void setNome(String n) { nome = n; }

    public int getIdade() { return idade; }
    public void setIdade(int i) { idade = i; }

    public String getCidade() { return cidade; }
    public void setCidade(String c) { cidade = c; }

    public void apresentar() {
        System.out.println("Olá, sou " + nome + ", tenho " + idade + " anos e moro em " + cidade + ".");
    }

    public static void main(String[] args) {
        Pessoa p = new Pessoa("Ana", 22, "Campo Grande");
        p.apresentar();
    }
}
```

---

## 🧩 2. Ordenações – Bubble, Insertion e Selection Sort

### 🔹 Descrição

Três vetores distintos, cada um sendo ordenado com um algoritmo diferente. Exibe o vetor antes e depois da ordenação.

```java
public class Ordenacoes {
    public static void main(String[] args) {
        int[] bubble = {5, 3, 8, 1, 2};
        int[] insertion = {7, 4, 2, 9, 1};
        int[] selection = {6, 3, 9, 0, 5};

        System.out.println("Antes do Bubble:");
        mostra(bubble);
        bubbleSort(bubble);
        System.out.println("Depois do Bubble:");
        mostra(bubble);

        System.out.println("\nAntes do Insertion:");
        mostra(insertion);
        insertionSort(insertion);
        System.out.println("Depois do Insertion:");
        mostra(insertion);

        System.out.println("\nAntes do Selection:");
        mostra(selection);
        selectionSort(selection);
        System.out.println("Depois do Selection:");
        mostra(selection);
    }

    static void bubbleSort(int v[]) {
        for (int i = 0; i < v.length - 1; i++) {
            for (int j = 0; j < v.length - 1 - i; j++) {
                if (v[j] > v[j + 1]) {
                    int temp = v[j];
                    v[j] = v[j + 1];
                    v[j + 1] = temp;
                }
            }
        }
    }

    static void insertionSort(int v[]) {
        for (int i = 1; i < v.length; i++) {
            int chave = v[i];
            int j = i - 1;
            while (j >= 0 && v[j] > chave) {
                v[j + 1] = v[j];
                j--;
            }
            v[j + 1] = chave;
        }
    }

    static void selectionSort(int v[]) {
        for (int i = 0; i < v.length - 1; i++) {
            int menor = i;
            for (int j = i + 1; j < v.length; j++) {
                if (v[j] < v[menor]) menor = j;
            }
            int temp = v[i];
            v[i] = v[menor];
            v[menor] = temp;
        }
    }

    static void mostra(int v[]) {
        for (int x : v) System.out.print(x + " ");
        System.out.println();
    }
}
```

---

## 🔁 3. Rastro de Nomes – Vetor e Iterações

### 🔹 Descrição

Demonstra o uso de loops e a alteração de um vetor entre iterações.

```java
public class RastroDeNomes {
    public static void main(String[] args) {
        String[] nomes = {"Ana", "João", "Maria"};

        System.out.println("Primeira iteração:");
        for (int i = 0; i < nomes.length; i++) {
            System.out.println("Nome: " + nomes[i]);
        }

        // Alteração no vetor
        nomes[1] = "Pedro";

        System.out.println("\nSegunda iteração (após alteração):");
        for (String n : nomes) {
            System.out.println("Nome: " + n);
        }
    }
}
```

---

## 💰 4. Banco – Herança, Encapsulamento e Herança Adjacente

```java
class Conta {
    private String titular;
    private double saldo;

    public Conta(String t, double s) {
        titular = t;
        saldo = s;
    }

    public String getTitular() { return titular; }
    public double getSaldo() { return saldo; }

    public void depositar(double valor) {
        saldo += valor;
    }

    public void sacar(double valor) {
        if (saldo >= valor) saldo -= valor;
    }

    public void mostrar() {
        System.out.println(titular + " - Saldo: R$ " + saldo);
    }
}

class ContaPoupanca extends Conta {
    public ContaPoupanca(String t, double s) {
        super(t, s);
    }

    public void renderJuros() {
        depositar(getSaldo() * 0.05);
    }
}

class ContaCorrente extends Conta {
    public ContaCorrente(String t, double s) {
        super(t, s);
    }

    public void cobrarTaxa() {
        sacar(10);
    }
}

public class BancoMain {
    public static void main(String[] args) {
        ContaPoupanca p = new ContaPoupanca("João", 1000);
        ContaCorrente c = new ContaCorrente("Maria", 800);

        p.renderJuros();
        c.cobrarTaxa();

        p.mostrar();
        c.mostrar();
    }
}
```

---

## ⚔️ 5. RPG – Herança, Polimorfismo e Encapsulamento

```java
class Personagem {
    private String nome;
    private int nivel;

    public Personagem(String n, int lvl) {
        nome = n;
        nivel = lvl;
    }

    public String getNome() { return nome; }
    public int getNivel() { return nivel; }

    public void atacar() {
        System.out.println(nome + " ataca de forma genérica!");
    }
}

class Guerreiro extends Personagem {
    private String arma;

    public Guerreiro(String n, int lvl, String a) {
        super(n, lvl);
        arma = a;
    }

    public void atacar() {
        System.out.println(getNome() + " ataca com " + arma + "!");
    }
}

class RPGMain {
    public static void main(String[] args) {
        Personagem p = new Personagem("Aventureiro", 1);
        Guerreiro g = new Guerreiro("Conan", 5, "Espada");

        p.atacar();
        g.atacar();
    }
}
```

---

## 📘 6. Questões Teóricas (Resumo de Conceitos)

### 1. Encapsulamento

* **Resposta:** Proteção dos dados internos da classe, acesso controlado por métodos.
* **Símbolo UML:** `-` (privado)

### 2. Herança

* **Resposta:** Reutilização de código e especialização de classes (palavra-chave `extends`).

### 3. Polimorfismo

* **Resposta:** Permite que classes diferentes respondam de formas distintas ao mesmo método.

### 4. UML – Visibilidade

| Símbolo | Tipo      | Acesso                   |
| ------- | --------- | ------------------------ |
| `+`     | Público   | Acesso total             |
| `-`     | Privado   | Somente dentro da classe |
| `#`     | Protegido | Classe e subclasses      |

---

## 📖 7. Mini Guia de Revisão

| Conceito           | Significado                                 | Palavra-chave                |
| ------------------ | ------------------------------------------- | ---------------------------- |
| **Encapsulamento** | Protege dados internos da classe            | `private`, getters e setters |
| **Herança**        | Classe filha aproveita código da classe pai | `extends`                    |
| **Polimorfismo**   | Mesmo método, comportamento diferente       | Sobrescrita (`@Override`)    |
| **Construtor**     | Inicializa atributos ao criar o objeto      | `public Classe(...)`         |
| **Vetor**          | Estrutura que guarda vários valores         | `int[]`, `String[]`          |
| **Loop**           | Repetição de código                         | `for`, `while`               |
| **Ordenação**      | Coloca elementos em ordem                   | Bubble, Insertion, Selection |

---

📎 **Dica final:**
Este portfólio cobre todos os tópicos práticos e teóricos básicos de POO com Java.
Ideal para revisão rápida antes da prova e para uso como referência no GitHub.