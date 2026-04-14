# 📘 README — Projeto AOP (Sistema Bancário)

## 📌 Descrição

Este projeto demonstra o uso conjunto de **Programação Orientada a Objetos** e **Programação Orientada a Aspectos** na construção de um sistema bancário simples.
A verificação de saldo insuficiente é tratada como uma **preocupação transversal**, aplicada por meio de aspectos.

---

## 🎯 Objetivo

Aplicar AOP para:

* Evitar duplicação de código
* Separar regras transversais (ex: validação de saldo)
* Melhorar organização e manutenção

---

## 🏗️ Estrutura do Projeto

```
banco/
 ├── Conta.java
 ├── ContaCorrente.java
 ├── ContaPoupanca.java
 ├── Main.java
aspecto/
 ├── VerificacaoSaldoAspect.aj
```

---

## ⚙️ Tecnologias Utilizadas

* Java
* **AspectJ**

---

## 🧠 Conceitos Aplicados

### 🔹 POO

* Classes e herança
* Encapsulamento
* Reutilização de código

### 🔹 AOP

* Aspecto (Aspect)
* Pointcut
* Advice (before)
* Weaving

---

## 💡 Funcionamento

* O sistema permite realizar saques em diferentes tipos de contas
* Antes do saque, um **aspecto intercepta a execução**
* Se o saldo for insuficiente:

  * Exibe mensagem de erro
  * Impede a operação

---

## ▶️ Exemplo de Execução

```
Saque realizado: 80
ERRO: Saldo insuficiente!
```

---

## 🚀 Como Executar

1. Instale o Java (JDK)
2. Configure o **AspectJ**
3. Compile o projeto:

```
ajc *.java aspecto/*.aj
```

4. Execute:

```
java Main
```

---

## 📚 Aprendizados

* Integração entre POO e AOP
* Separação de responsabilidades
* Aplicação prática de aspectos em Java

---

## 🧾 Conclusão

O projeto evidencia como a **Programação Orientada a Aspectos** pode complementar a orientação a objetos, promovendo um código mais limpo, reutilizável e modular.

@manoel_titto
