# Periodic Lab

Uma experiência visual e interativa para explorar, compreender e memorizar os 118 elementos químicos.

## O que você encontra

- Tabela periódica interativa com os 118 elementos.
- Famílias químicas diferenciadas por cores e legenda.
- Busca por nome, símbolo ou número atômico.
- Filtros por classificação química.
- Fichas individuais com informações de cada elemento.
- Marcação de elementos aprendidos e acompanhamento de progresso.
- Quiz com perguntas aleatórias.
- Flashcards para revisão.
- Interface responsiva para desktop e dispositivos móveis.

## Tecnologias

HTML5, CSS3, JavaScript moderno e LocalStorage.

## Executar localmente

A aplicação é estática e não exige instalação de dependências. Para testar, restaure o arquivo-fonte compactado:

```bash
gzip -dc src/index.html.gz > index.html
```

Depois, abra `index.html` no navegador.

## Publicação

O deploy é automatizado pelo GitHub Actions com GitHub Pages. Cada atualização enviada à branch `main` executa o fluxo de publicação.

## Dados

Massas entre colchetes representam números de massa de isótopos representativos para elementos sem peso atômico padrão. O conteúdo tem finalidade didática introdutória.
