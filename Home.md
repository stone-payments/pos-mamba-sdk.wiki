# MambaSDK

## O que é?

Este repositório é responsável por todos os pacotes publicados no *npm* com o namespace `@mamba`. Cada pacote foi desenvolvido para que fosse o mais fácil e automático possível atualizar as dependências de um aplicativo Mamba. 

## Estrutura

```
MambaSDK                # -> Raíz do diretório da SDK
├── packages            # -> Diretório de todos os pacotes "@mamba/*"
│   ├── cli             # -> CLI "@mamba/cli"
│   ├── components      # -> Componentes em svelte
│   ├── configs         # -> Configurações reutilizáveis de ferramentas
│   ├── pos             # -> Pacote de acesso a API dos drivers do POS e do simulador
│   │   ├── api         # -> Diretório com os módulos de acesso a APIs do pos
│   │   ├── drivers     # -> Wrappers e simulações de drivers
│   │   └── simulator   # -> Diretório do simulador web do Mamba
│   ├── store           # -> Store do svelte para os apps "@mamba/store"
│   ├── styles          # -> Estilos gerais do Mamba
│   └── webpack         # -> Pacote responsável pelo build de aplicações Mamba
└── tools               # -> Ferramentas de uso interno da SDK
```