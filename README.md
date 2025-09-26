
# 💰 Calculadora de Gorjetas Simples

Este é um projeto simples e elegante de uma calculadora de gorjetas, desenvolvido com **HTML**, **CSS** e **JavaScript** puro. O objetivo é calcular rapidamente o valor total a ser pago, incluindo uma taxa de serviço (gorjeta) de **10%** sobre o valor consumido.

## ✨ Funcionalidades

* **Cálculo Rápido:** Adiciona automaticamente 10% ao valor de consumo informado.
* **Validação de Entrada:** Verifica se o valor digitado é um número válido e positivo.
* **Formatação Monetária:** Exibe o resultado final formatado em **Real Brasileiro (R$)**.
* **Design Responsivo:** Layout centralizado e moderno, adaptável a diferentes tamanhos de tela.

## 💻 Tecnologias Utilizadas

* **HTML5:** Estrutura básica da calculadora.
* **CSS3:** Estilização moderna com gradientes e um design limpo.
* **JavaScript (ES6+):** Lógica de cálculo, manipulação do DOM e validação.

## 🚀 Como Usar

1.  **Clone o Repositório** (Se estivesse em um, mas você pode simplesmente salvar os arquivos):
    ```bash
    # Exemplo de comando
    git clone [URL_DO_SEU_REPOSITORIO]
    cd calculadora-gorjetas
    ```
2.  **Abra o Arquivo:** Simplesmente abra o arquivo `index.html` em seu navegador.
3.  **Digite o Valor:** Insira o valor total da sua comanda no campo de texto.
4.  **Calcule:** Clique no botão **"Calcular Total"**.
5.  **Veja o Resultado:** O valor final (consumo + 10% de gorjeta) será exibido logo abaixo.

## 📂 Estrutura do Projeto

O projeto é composto por três arquivos principais:

| Arquivo | Descrição |
| :--- | :--- |
| `index.html` | A estrutura da página web, incluindo o formulário de entrada e o botão. |
| `style.css` | Define a aparência (cores, layout, fontes) da calculadora. |
| `app.js` | Contém a lógica JavaScript para calcular a gorjeta e atualizar o DOM. |

## 💡 Detalhes do Código (app.js)

O cálculo é simples e direto:

```javascript
// Obtém o valor digitado
const valor = parseFloat(campoValor.value);

// Realiza o cálculo (valor + 10%)
const valorFinal = valor * 1.10;

// Exibe o resultado formatado como R$
resultadoDiv.textContent = formatarReal(valorFinal); 
````

A função `formatarReal(valor)` utiliza a API `toLocaleString` para garantir a formatação correta em moeda brasileira (`pt-br`, `BRL`):

```javascript
function formatarReal(valor){
    return valor.toLocaleString('pt-br', {style: 'currency', currency: 'BRL'})
}
```

-----

## 🎨 Estilização

O CSS usa um gradiente de cores verde (\#38ef7d e \#11998e) para um visual moderno e agradável, com a caixa principal centralizada na tela.

-----

Feito com ❤️ por [s7lima](https://github.com/s7lima)
