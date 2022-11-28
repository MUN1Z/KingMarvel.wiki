# **Welcome to the KingMarvel wiki!**

## Objetivo

O objetivo principal do projeto é desenvolver um sistema para listar e detalhar os dados de personagens da Marvel, e além disso, ser possível com que o usuário realize ações para como favoritar e desfavoritar os personagens de sua escolha (No máximo 5 personagens).
O sistema terá uma integração direta com a API da Marvel, que é responsável por entregar diversos dados sobre os seus personagens e séries. Além de possuir um banco de dados em onde inicialmente ficará armazenado as informações de quais personagens foram favoritos. 

## Escopo

**FrontEnd**: Serão desenvolvidas todas as telas de interface gráfica do sistema utilizando o framework de desenvolvimento web VueJS.

**BackEnd**: Será desenvolvido uma API em DotNet 7, que irá conter todos os endpoints necessários para suprir o FrontEnd e realizar as integrações com a API da Marvel.

**DataBase**: Será desenvolvido um banco de dados utilizando o SQLServer, utilizando o framework de ORM EntityFrameworkCore utilizando a estratégia de CodeFirst para criação do mesmo.

![image](https://user-images.githubusercontent.com/17263249/204138661-7a033cbf-2b69-4830-8533-895f66043eed.png)

## Requisitos Solicitados

**Listar Personagens:**

Desenvolver a tela e componentes necessários para a visualização de personagens no FrontEnd.

Desenvolver os endpoints, serviços, integrações e testes necessários para a listagem de personagens no BackEnd.

**Favoritar e Desfavoritar Personagens:**

Desenvolver componentes necessários para a favoritar e desfavoritar personagens no FrontEnd.

Desenvolver o endpoint, serviço, repositório e testes necessários para a favoritar e desfavoritar personagens no BackEnd.

Limitar a 5 personagens favoritos.

**Ordenar Personagens:**

Exibir personagens ordenados pelo Favorito e Nome.

**Filtrar Personagens:**

Filtrar personagens por Nome, Todos/Favoritos.

**Detalhar Personagem:**

Exibir um modal com detalhes do personagem.
