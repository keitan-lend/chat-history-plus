# Chat History Plus

**Aperte ↑. Recupere sua última ação. Continue jogando!**

Quem utiliza o Roll20 provavelmente conhece a praticidade de pressionar a seta para cima no chat e recuperar a última ação executada.

No Foundry VTT, esse comportamento é limitado: o histórico nativo recupera o que foi digitado manualmente, mas não as rolagens disparadas diretamente pela ficha ou por macros.

O **Chat History Plus** resolve essa limitação!

Com ele, você pode recuperar pelo chat não apenas mensagens digitadas, mas também rolagens de poderes, magias, perícias e macros executadas pela ficha ou pela hotbar.

Desenvolvido especialmente para **Tormenta20**, o módulo traz uma experiência de histórico de chat muito mais completa e prática.

---

## ✨ O que o módulo oferece?

- **Histórico ampliado:** recupera ações executadas, mesmo quando elas não foram digitadas diretamente no chat.
- **Macros da hotbar:** registra o comando da macro executada e permite recuperá-lo pelo histórico.
- **Ações da ficha:** reconhece cliques em poderes, magias e perícias.
- **Rolagens manuais:** mantém o comportamento de recuperação de fórmulas e mensagens digitadas.
- **Reexecução de macros:** ao recuperar uma macro e pressionar Enter sem modificar seu conteúdo, ela é executada novamente.
- **Navegação pelo histórico:** utilize as setas ↑ e ↓ para percorrer as entradas anteriores e posteriores.

## ⌨️ Como funciona?

O funcionamento é simples: utilize o campo de mensagem do chat normalmente.

### 1. Execute uma ação

Você pode:

- Digitar uma mensagem ou comando no chat.
- Realizar uma rolagem manual.
- Clicar em um poder, magia ou perícia diretamente na ficha.
- Executar uma macro pela hotbar ou pelo diretório de macros.

### 2. Pressione a seta ↑

O comando ou ação anterior será recuperado no campo de mensagem.

Continue pressionando ↑ para navegar pelas entradas anteriores.

### 3. Pressione Enter

O comportamento depende do tipo de entrada recuperada:

**Macros executadas**

Se você recuperar uma macro e pressionar Enter sem editar o conteúdo, o módulo executa novamente a macro original.

Isso reproduz o comportamento de executar a ação pela hotbar, incluindo seus efeitos completos.

**Rolagens de itens da ficha**

Poderes, magias e perícias acionados diretamente pela ficha são recuperados como comandos que permitem executar novamente a ação correspondente.

**Rolagens manuais**

Rolagens avulsas são recuperadas como fórmulas de dados, utilizando o comando `/r`.

**Mensagens de texto**

Mensagens sem vínculo com macros ou itens são recuperadas como texto normal.

### E se eu editar o comando?

Sem problemas!

Se você modificar o conteúdo recuperado antes de pressionar Enter, o módulo deixa de tentar executar a macro original.

O Foundry passa a tratar o conteúdo editado como uma mensagem ou comando normal.

---

## 🔍 Como o histórico identifica as ações?

O módulo utiliza três mecanismos para identificar a origem de cada entrada, respeitando esta ordem de prioridade:

| Prioridade | Origem | O que é recuperado |
|---|---|---|
| 1 | Macro executada | O comando exato salvo na macro. |
| 2 | Clique em item da ficha | Um comando para executar novamente o poder, magia ou perícia. |
| 3 | Rolagem ou mensagem avulsa | A fórmula de dados ou o texto da mensagem. |

Isso permite recuperar ações que normalmente não seriam registradas pelo histórico nativo do Foundry.

---

## 📦 Instalação

### Dependência obrigatória: libWrapper

O Chat History Plus utiliza o **libWrapper** para interceptar a execução de macros e registrar seus comandos.

Essa dependência é obrigatória. Sem ela, o Foundry não permitirá ativar o módulo.

Se ainda não tiver o libWrapper instalado:

1. Abra o Foundry VTT.
2. Acesse **Configurar e Instalar → Módulos de Complemento → Instalar Módulo**.
3. Cole o endereço abaixo no campo **URL do Manifesto**:

   `https://github.com/ruipin/fvtt-lib-wrapper/releases/latest/download/module.json`

4. Clique em **Instalar**.
5. Ative o libWrapper no mundo.

### Instalação pelo Foundry VTT

1. Abra o Foundry VTT.
2. Acesse **Configurar e Instalar → Módulos de Complemento → Instalar Módulo**.
3. Cole o endereço abaixo no campo **URL do Manifesto**:

   `https://github.com/keitan-lend/chat-history-plus/releases/latest/download/module.json`

4. Clique em **Instalar**.
5. Entre no mundo de Tormenta20.
6. Acesse **Configurar Partida → Gerenciar Módulos**.
7. Ative o **Chat History Plus**.

### Instalação manual

1. Acesse o [repositório do Chat History Plus](https://github.com/keitan-lend/chat-history-plus).
2. Baixe o ZIP do código pelo botão **Code → Download ZIP**.
3. Extraia o conteúdo na pasta `Data/modules/chat-history-plus`.
4. Confirme que o arquivo `module.json` está diretamente dentro dessa pasta.
5. Certifique-se de que o libWrapper está instalado e ativo.
6. Reinicie o Foundry VTT ou atualize a lista de pacotes na tela de configuração.
7. Ative o módulo no mundo.

---

## 🛠️ Diagnóstico de problemas

O módulo registra informações de diagnóstico no console do navegador.

Caso alguma ação não seja recuperada corretamente, você pode verificar o console pressionando **F12** e acessando a aba **Console**.

Algumas mensagens úteis:

| Mensagem | Significado |
|---|---|
| `macro executada` | O módulo identificou a execução de uma macro. |
| `clique capturado` | O módulo identificou o clique em um item da ficha. |
| `adicionado ao histórico` | Uma entrada foi registrada com sucesso. |
| `clique na ficha ignorado` | O elemento clicado não foi reconhecido como um item da ficha. |

Se você utiliza uma ficha alternativa e os cliques não são reconhecidos, pode ser necessário adaptar o mecanismo de identificação dos itens.

Ao relatar um problema, envie as mensagens relevantes do console e informe qual ficha ou módulo estava utilizando.

---

## ℹ️ Compatibilidade

- **Foundry VTT:** versão 14.
- **Versão verificada:** 14.370.
- **Sistema principal:** Tormenta20.
- **Dependência obrigatória:** libWrapper.
- **Idioma:** Português (Brasil).

O módulo foi desenvolvido para o fluxo de rolagens do Tormenta20. O reconhecimento de cliques em fichas alternativas depende de como elas identificam seus itens na interface.

---

## 🧩 Sobre o projeto

O Chat History Plus é um módulo independente, desenvolvido para melhorar a experiência de utilização do chat no Foundry VTT.

**Desenvolvedor:** [keitan-lend](https://github.com/keitan-lend)

**Repositório:** https://github.com/keitan-lend/chat-history-plus

---

**Menos repetição. Mais agilidade. Que suas próximas rolagens estejam sempre a uma seta de distância!**