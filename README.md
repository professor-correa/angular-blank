# Angular Blank

Como criar um projeto Angular do zero com o Angular CLI.

## Criando o projeto

```bash
npm install -g @angular/cli
ng new meu-projeto
cd meu-projeto
ng serve
```

Abra `http://localhost:4200` no navegador.

Durante o `ng new`, o CLI pergunta o formato de estilo (CSS, SCSS...) e se você quer SSR. Para começar, escolha **CSS** e **não** para o SSR.

## Estrutura

| Arquivo | Para que serve |
|---|---|
| `src/main.ts` | ponto de entrada, inicia o app |
| `src/index.html` | a página onde o app é montado |
| `src/app/app.ts` | o componente principal |
| `src/app/app.html` | o template do componente |
| `src/app/app.css` | o estilo do componente |
| `src/app/app.routes.ts` | as rotas do app |
| `angular.json` | configuração do projeto |

## O exemplo

O componente `App` tem um contador usando **signal**, a forma atual do Angular de guardar estado:

```ts
count = signal(0);

increment() {
  this.count.update((value) => value + 1);
}
```

No template, `{{ count() }}` mostra o valor e `(click)` chama o método.

## Comandos

```bash
ng serve                 # servidor de desenvolvimento
ng build                 # build de produção
ng test                  # testes
ng generate component x  # cria um componente novo
```

## Exercício

Crie um botão que zera o contador e um componente `Header` com `ng generate component header`.
