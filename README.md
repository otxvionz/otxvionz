# Otávio Norberto

**Engenharia de Software na UniAnchieta** · Desenvolvimento web e automação

[Projetos](#projetos) &nbsp; / &nbsp; [Tecnologias](#tecnologias) &nbsp; / &nbsp; [English](#english) &nbsp; / &nbsp; [Repositórios ↗](https://github.com/otxvionz?tab=repositories)

Desenvolvo sites e aplicações em Python. Gosto de trabalhar tanto na interface que as pessoas usam quanto na forma de organizar os dados por trás dela. Busco um estágio em desenvolvimento de software.

## Projetos

### [Associação São Gabriel ↗](https://github.com/otxvionz/associacao-sao-gabriel)

`JavaScript` `HTML` `CSS`

Desenvolvi um site responsivo para ajudar famílias a encontrar uma das sete creches da associação. A busca filtra as unidades e cada creche tem uma página com fotos, endereço e contato.

[Explorar a busca](https://github.com/otxvionz/associacao-sao-gabriel/blob/main/app.js) · [Ver a página de unidade](https://github.com/otxvionz/associacao-sao-gabriel/blob/main/unidade.html)

<details>
<summary><strong>Como atualizar sete páginas em um só lugar?</strong></summary>

Separei os dados das creches do código que monta as páginas. A lista e a página individual consultam o mesmo arquivo, <a href="https://github.com/otxvionz/associacao-sao-gabriel/blob/main/dados.js"><code>dados.js</code></a>. Quando uma unidade muda de telefone, basta editar um registro.

```mermaid
flowchart TD
    A["dados.js"] --> B["Busca de creches"]
    A --> C["Página da unidade"]
    B --> D["Lista filtrada"]
    D -->|Escolher uma creche| C
    C --> E["Fotos, endereço e telefone"]
```

</details>

### TaskFlow · Gestão de projetos acadêmicos

`Python` `Flask` `Jinja2` `SQLite`

Em equipe, desenvolvemos uma aplicação para organizar trabalhos da faculdade. Os alunos podem cadastrar projetos e acompanhar as tarefas de cada entrega.

<details>
<summary><strong>Como uma tarefa chega à tela?</strong></summary>

Quando o navegador solicita a página de tarefas, uma rota do Flask consulta o SQLite. O Jinja2 usa os registros para montar a página HTML que o navegador recebe.

```mermaid
sequenceDiagram
    participant N as Navegador
    participant F as Flask
    participant B as SQLite
    N->>F: GET /tarefas
    F->>B: Consultar tarefas
    B-->>F: Registros
    F-->>N: Página HTML
```

</details>

### [Lógica de programação ↗](https://github.com/otxvionz/Algorithm-and-programming-logic)

Reúno aqui exercícios de algoritmos. Uma das minhas formas de testar uma solução é procurar valores que ficam bem no limite de uma regra.

**Mini desafio** · Uma loja dá 10% de desconto em compras acima de R$ 500 e 5% em compras acima de R$ 200. Os descontos não se acumulam. Quanto paga quem compra exatamente R$ 500?

<details>
<summary>R$ 450,00</summary>

Esse seria o total com 10%. A condição <code>total &gt; 500</code> exclui o próprio 500. Tente a outra faixa.

</details>
<details>
<summary>R$ 475,00</summary>

Acertou! R$ 500 está acima de R$ 200 e entra na faixa de 5%. O desconto é de R$ 25.

```python
def total_com_desconto(total):
    if total > 500:
        return total * 0.90
    if total > 200:
        return total * 0.95
    return total

assert total_com_desconto(500) == 475
```

</details>
<details>
<summary>R$ 500,00</summary>

Compras de até R$ 200 ficam sem desconto. R$ 500 já passou desse limite.

</details>

## Tecnologias

| Área | Ferramentas que uso |
| --- | --- |
| Aplicações e automação | Python, Flask, Jinja2 |
| Interfaces | HTML, CSS, JavaScript, Figma |
| Orientação a objetos | Java |
| Bancos de dados | SQLite, SQL Server |
| Versionamento | Git, GitHub |

## English

<details>
<summary><strong>About me and selected work</strong></summary>

I'm Otávio, a Software Engineering student at UniAnchieta in Brazil. I'm looking for a software development internship, with a particular interest in web applications and Python automation.

I built a [responsive website for Associação São Gabriel](https://github.com/otxvionz/associacao-sao-gabriel) to help families find and contact one of seven childcare centers. The search results and individual pages share a single data source.

For **TaskFlow**, my team built a Flask application to organize coursework and track tasks by project. We used SQLite for storage and Jinja2 for page rendering.

</details>

[Voltar ao início ↑](#otávio-norberto)
