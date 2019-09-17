- [Aula 01 - Apresentação](#aula-01---apresenta%c3%a7%c3%a3o)
- [Aula 02 - Introdução. Linguagem JavaScript: Variáveis e *scope*, tipos primitivos e objetos](#aula-02---linguagem-javascript-vari%c3%a1veis-e-scope-tipos-primitivos-e-objetos)

---

# Aula 01 - Apresentação.

_09-09-2019 (11:00/14h00 - G.2.06)_

**Sumário**

- Apresentação da disciplina de Programação na Internet -- PI
- Regras de avaliação
- Bibliografia
- Documentação suplementar: [nodeschool.io](https://nodeschool.io/) e [github.com/maxogden/art-of-node](https://github.com/maxogden/art-of-node)

---

- V8 JavaScript Engine projeto open-source de uma máquina virtual da Google, parte integrante do Browser Chrome, lançado em 2008.
- **V8** como um **Ambiente Virtual de Execução** com as mesmas características de outros ambientes como JVM, ou CLR.
- Os componentes são distribuídos em código fonte JavaScript, podendo o JavaScript ter também uma perspetiva de linguagem intermédia como target de compiladores de linguagens como o Scala, Clojure, entre outras.
- O ambiente Node.js concilia a **máquina virtual V8 + modelo de distribuição e reutilização de componentes** -- **NPM** package manager

- Standard de uma linguagem de script. **ECMA – 262**

- Evolução histórica do Javascript desde o seu aparecimento em 1995 com o objetivo inicial de uma linguagem de scripting para o browser, até à versão EcmaScript 6

- Ambiente de desenvolvimento:
  - Editor e.g. Visual Code, Notepad++, InteliJ, etc.
  - Modo use strict
  - **ESLint** -- Javascript linter

---
**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-1920i-LI52D/commit/85b8626910aef0c6db09308da83b6ded81b8bc0d)

- [Node.js](https://nodejs.org/)
- [V8 wiki](https://github.com/v8/v8/wiki)
- [ECMA-262](https://www.ecma-international.org/publications/files/ECMA-ST/Ecma-262.pdf) - Especificação/norma da linguagem JavaScript (aka. ECMAScript)
- [npm](https://www.npmjs.com/)
- [nodeschool.io](https://nodeschool.io/)
- [TPC 01](TPC#tpc-01)

---

# Aula 02 - Introdução. Linguagem JavaScript: Variáveis e *scope*, tipos primitivos e objetos

_16-09-2019 (11:00/14h00 - G.2.06)_

- World Wide Web (WWW)
  - História
  - Arquitetura
    - Cliente (*browser*)
    - Servidor de hipertexto
    - Protocolo de interação entre cliente e servidor (*Hypertext Transfer Protocol*)

- Arquitetura Cliente <=> Servidor
- Distinção entre tecnologias Web de cliente (browser) e servidor.
  - Cliente: HTML, CSS, JavaScript
  - Servidor: **Node.js**, PHP, Java, .NET, C/C++, etc.
- Evolução histórica de PI e crescendo da importância do Javascript. 
- Evolução da tecnologia de servidor até ao **Node.Js**.
- Standard de uma linguagem de script. **ECMA – 262**
- Evolução histórica do Javascript desde o seu aparecimento em 1995 com o objetivo inicial de uma linguagem de scripting para o browser, até à versão EcmaScript 6

---

- Análise das características da linguagem de programação Javascript como: dinâmica, funcional, untyped, e interpretada.

- Scopes:
  - `let` e `const` – variáveis que **NÃO** podem ser usadas fora do bloco em que foram declaradas. _Temporal Dead Zone_
  - `var` - scope da função onde é declarada. Recomendação de **NÃO** usar.
- Sistema de tipos EcmaScript edição 6: `Object` e **Primitivos** (todos os outros que não são `Object`)
- Tipos Primitivos: `Undefined`, `Null`, `Boolean`, `Number`, `String`.
- operador `typeof` e `instanceof`
- Objetos
  - Um **objeto** em JavaScript é um contentor de pares nome-valor!
  - **Objeto Literal**: `{ prop1: valor1, prop: valor2, …}`
  - **propriedades** são membros de um objeto que armazenam valores.
  - Uma propriedade que armazena uma função é um **método**
  - 2 sintaxes para acesso a propriedades:
    - *Dot notation*: - `obj.propName`
      - Apenas pode ser usada para acesso a propriedades com nomes que são identificadores válidos
    - *Subscript notation*
      - Aceder a uma **propriedade** com nome dado por uma expressão: `obj[exp]`
      - Pode ser usada para acesso a propriedades cujo nome não é um identificador válido
      - Chamar um método com nome dado por uma expressão: `obj[exp]()`
  - Introspeção sobre objetos em Javascript  :
    - Enumeração sobre nomes das propriedades  de um objeto – `for(var key in objRef)`
- Arrays
  - Arrays literais: [“elem1”, , “elem2”] -- a posição 1 fica com o elemento undefined
  - Crescem automaticamente, como List do Java ou .Net
  - Não são tipificados, logo são heterogéneos.
  - Os elementos são obtidos por uma chave numérica, ou em string, tal como para as outras propriedades
  - A principal diferença para os objetos é que têm uma propriedade length.
---

**Recursos**

- [Código da aula]()
- World Wide Web - [Proposta original](https://www.w3.org/History/1989/proposal.html) de *Tim Berners-Lee*
- [Node.js](https://nodejs.org/)
- [npm](https://www.npmjs.com/)
- [nodeschool.io](https://nodeschool.io/)
- [Data Structures: Chapter 4: Objects and Arrays](https://eloquentjavascript.net/04_data.html)

---

# Aula 03 - Linguagem JavaScript: Funções

_17-09-2019 (12:30/14h00 - G.2.21)_

- As funções são declaradas como literais que criam um valor função. 2 formas (existe uma 3ª forma):
  - função sem nome - definição de função - e.g. `function () {}` (função anónima)
  - função com nome - declaração de função - e.g. `function foo()` {}
- Uma função tem uma propriedade `name` que guarda o nome declarado na função.
- Funções anónimas têm a propriedade `name` igual a _string_ vazia (`""`).
- O nome da variável que refere uma função != da propriedade name dessa função
- O número de argumentos, não tem que coincidir com o número de parâmetros
- *Scope* (visibilidade) de uma função e de um bloco.
- *Closure* de uma função:
  - Criado um novo por cada invocação da função
  - Pode ter um tempo de vida superior à execução dessa chamada à função, se ficarem acessíveis funções criadas nessa chamada

---


