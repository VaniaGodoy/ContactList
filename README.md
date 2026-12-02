# ContactList

Aplicativo Android desenvolvido em **Kotlin** para gerenciamento de uma lista de contatos, 
criado no contexto da disciplina de **Sistemas para Dispositivos Móveis (SDM)** — IFSP Câmpus São Carlos.

## Funcionalidades

- Listagem de contatos com `ListView` e adaptador personalizado (`ContactAdapter`)
- Carga inicial automática com 10 contatos de exemplo em memória
- Cadastro de novos contatos pelo menu da barra superior (`Toolbar`)
- Visualização dos detalhes de um contato com toque simples (modo somnte leitura)
- Edição e remoção de contatos pelo menu de contexto (toque longo no item), com aviso em `Toast` ao remover
- Comunicação entre telas com `Intent`, `Parcelable` e `ActivityResultLauncher`

## Tecnologias e Recursos Utilizados

- **Linguagem:** Kotlin
- **Interface:** Android Views (XML), `ListView`, `Toolbar`, Menus (`OptionsMenu` e `ContextMenu`) e **ViewBinding**
- **Navegação entre telas:** `Intent` + `ActivityResultContracts.StartActivityForResult`
- **Serialização de objetos:** `Parcelable` (`Contact`)
- **Armazenamento:** Lista em memória (`MutableList<Contact>`)
- **IDE:** Android Studio

## Demonstração de Tela

<img src="imagens/telaInicial.jpeg" width="250" alt="Tela Inicial">

<img src="imagens/telaAdd.jpeg" width="250" alt="Tela adicionar contato">

<img src="imagens/telaAddSalvo.jpeg" width="250" alt="Tela contato salvo">

<img src="imagens/telaAddRemove.jpeg" width="250" alt="Tela Inicial opção remove contato">

## Desenvolvido

**Vania Godoy** para a disciplina de **SDM (IFSP — Câmpus São Carlos)**.
