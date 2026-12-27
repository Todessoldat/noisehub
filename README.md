<p align="center">
  <img src="image/logo/logo.png" alt="NoiseHub" width="180">
</p>

# NoiseHub

Portal web dedicado à cultura do rock e do metal.

**HTML5 · CSS3 · Bootstrap 5 · Git e GitHub**

[Funcionalidades](#funcionalidades) · [Como executar](#como-executar) · [Estrutura](#estrutura-do-projeto) · [Contribuições](#contribuições)

## Sobre o projeto

O NoiseHub reúne informações sobre bandas, estilos musicais, álbuns, notícias, eventos e a história do rock e do metal. O projeto apresenta uma interface temática e responsiva, com páginas interligadas e componentes do Bootstrap.

O repositório registra o desenvolvimento colaborativo de um portal front-end. Seu conteúdo atual é apresentado como uma demonstração web estática.

## Funcionalidades

| Página | Finalidade |
| --- | --- |
| [Início](index.html) | Apresentação do portal e destaque de bandas. |
| [Bandas](bandas.html) | Catálogo de estilos musicais e bandas, com informações em modais. |
| [Notícias](noticias.html) | Manchetes e conteúdos do universo rock e metal. |
| [Agenda](agenda.html) | Apresentação de eventos e calendário. |
| [Hall da Fama](hallfama.html) | Rankings e destaques de bandas, artistas e álbuns. |
| [Contato](contato.html) | Interface de formulário e confirmação de envio. |
| [Login](login.html) | Interfaces de entrada e cadastro de usuários. |

### Estado atual

- As páginas são estáticas, sem backend ou banco de dados neste repositório.
- Os formulários de login, cadastro e contato são demonstrativos: não implementam autenticação, persistência ou envio real de mensagens.
- Notícias, eventos e rankings são apresentados nas próprias páginas, sem integração automática com serviços de dados.
- O Bootstrap é carregado por CDN, portanto uma conexão à internet é necessária para carregar esses recursos.

## Tecnologias

| Tecnologia | Uso |
| --- | --- |
| HTML5 | Estrutura e conteúdo das páginas. |
| CSS3 | Estilização, identidade visual e layout. |
| Bootstrap 5 | Componentes da interface, navegação e responsividade. |
| Git / GitHub | Versionamento e colaboração no projeto. |

## Como executar

### Pré-requisitos

- Um navegador moderno.
- Git, se desejar clonar o repositório.
- Conexão à internet para os recursos do Bootstrap.

```bash
git clone https://github.com/Todessoldat/noisehub.git
cd noisehub
```

Abra o arquivo `index.html` diretamente no navegador. Não há necessidade de instalar dependências ou executar um processo de build.

Opcionalmente, se o Python estiver instalado, execute um servidor local a partir da raiz do projeto:

```bash
python -m http.server 8000
```

Acesse [http://localhost:8000](http://localhost:8000). Para interromper o servidor, pressione `Ctrl + C`.

## Estrutura do projeto

```text
noisehub/
├── index.html          # Página inicial
├── bandas.html         # Bandas e estilos
├── noticias.html       # Notícias
├── agenda.html         # Agenda de eventos
├── hallfama.html       # Hall da Fama
├── contato.html        # Formulário de contato
├── sucesso.html        # Tela de confirmação
├── login.html          # Login e cadastro
├── css/
│   └── style.css       # Estilos compartilhados
└── image/
    ├── HTMLBandas/     # Imagens do catálogo e dos modais
    ├── backg/          # Imagens de fundo
    ├── bandas/         # Imagens de bandas
    ├── img_agenda/     # Imagens de eventos
    ├── img_noticias/   # Imagens de notícias
    └── logo/           # Identidade visual
```

## Contribuições

Projeto desenvolvido em colaboração por:

- [@Todessoldat](https://github.com/Todessoldat)
- [@maticarmo1-dotcom](https://github.com/maticarmo1-dotcom)

Consulte o [histórico de commits](https://github.com/Todessoldat/noisehub/commits/main/) para acompanhar a evolução do projeto. As orientações para novas contribuições estão em [CONTRIBUTING.md](CONTRIBUTING.md).

Para relatar um problema, use a aba [Issues](https://github.com/Todessoldat/noisehub/issues).

## Direitos e créditos

O repositório não possui uma licença de distribuição definida. A presença de imagens, nomes ou marcas de artistas e bandas não implica autorização de uso comercial nem concessão de direitos sobre materiais de terceiros. Verifique as permissões correspondentes antes de redistribuir esses recursos.
