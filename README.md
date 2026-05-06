
---

````md
# ✂️ String Manipulation: Left, Right e Mid em Java

Em Java, não existem métodos nativos chamados `left`, `right` ou `mid` como em outras linguagens (ex: VB ou SQL). Porém, é possível obter o mesmo resultado utilizando `substring()`.

---

## 📌 Left (Esquerda)

Retorna os primeiros caracteres da string.

```java
String str = "HelloWorld";
String left = str.substring(0, 5); // "Hello"
````

---

## 📌 Right (Direita)

Retorna os últimos caracteres da string.

```java
String str = "HelloWorld";
String right = str.substring(str.length() - 5); // "World"
```

---

## 📌 Mid (Meio)

Retorna uma substring a partir de uma posição específica.

```java
String str = "HelloWorld";
String mid = str.substring(2, 7); // "lloWo"
```

---

## 📦 Alternativa com Apache Commons (`StringUtils`)

Se você prefere uma sintaxe mais direta (sem precisar calcular índices), a biblioteca Apache Commons Lang oferece métodos equivalentes:

```java
StringUtils.left(String str, int len);
StringUtils.right(String str, int len);
StringUtils.mid(String str, int pos, int len);
```

✔️ Mais legível
✔️ Menos propenso a erro de índice

---

## 🔍 Comparação com Outras Operações

Esses conceitos de *left/right/mid* são frequentemente confundidos com outras operações de string:

### ✂️ Trimming (Remoção de espaços)

Remove espaços no início e fim:

```java
String value = "  texto  ".trim(); // "texto"
```

---

### ➕ Padding (Preenchimento)

Adiciona espaços ou caracteres para atingir um tamanho:

```java
String padded = String.format("%-10s", "Hi"); // "Hi        "
```

Ou com Apache Commons:

```java
String padded = StringUtils.leftPad("42", 5, '0'); // "00042"
```

---

### 📏 Alinhamento

Usado para formatar saída (ex: console):

```java
System.out.printf("|%-10s|%n", "Hi");  // alinhado à esquerda
System.out.printf("|%10s|%n", "Hi");   // alinhado à direita
```

---

## 🧠 Resumo

| Operação | Método Java        | Alternativa           |
| -------- | ------------------ | --------------------- |
| Left     | `substring(0, n)`  | `StringUtils.left()`  |
| Right    | `substring(len-n)` | `StringUtils.right()` |
| Mid      | `substring(i, j)`  | `StringUtils.mid()`   |

---

## ✅ Conclusão

* Use `substring()` para soluções nativas e sem dependências
* Use `StringUtils` para maior legibilidade e segurança
* Evite erros de índice ao trabalhar com strings dinâmicas

---

```

---

```
