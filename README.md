<div align="center">

#  C&S Bank

### App Financeiro

Aplicativo Android de controle financeiro pessoal, desenvolvido como projeto escolar.

![Plataforma](https://img.shields.io/badge/plataforma-Android-3DDC84?logo=android&logoColor=white)
![Feito com](https://img.shields.io/badge/feito%20com-MIT%20App%20Inventor-F7941D)
![Banco de dados](https://img.shields.io/badge/banco-Firebase-FFCA28?logo=firebase&logoColor=black)
![Licença da extensão](https://img.shields.io/badge/ChartMaker-MIT-blue)

</div>

---

## 📱 Funcionalidades

| Recurso | Descrição |
|---|---|
| 💰 **Saldo** | Mostra o saldo atual da conta. |
| ⬆️ **Entradas** | Registra depósitos com valor e data, com validação dos campos. |
| ⬇️ **Saídas** | Registra gastos por categoria: Alimentação, Lazer, Outros, Transporte e Vestuário. |
| 🔎 **Consulta por data** | Busca os depósitos feitos em um dia específico. |
| 📊 **Gastos por categoria** | Mostra quanto foi gasto em cada categoria, com gráfico. |
| 💱 **Câmbio** | Converte valores usando cotações atualizadas em relação ao real. |
| 📈 **Simulador de juros** | Calcula o rendimento a partir do capital, da taxa e do número de meses. |
| 🏦 **Simulador de investimento** | Projeta o valor acumulado com investimento inicial, aportes mensais, taxa e prazo. |
| 🔗 **Compartilhamento** | Permite compartilhar informações do app. |
| 💡 **Dicas** | Link para um artigo sobre como economizar dinheiro. |

## 🛠️ Tecnologias

- [MIT App Inventor](https://appinventor.mit.edu/) 
- Firebase Realtime Database 
- Extensão [ChartMaker](https://github.com/MillsCS215AppInventorProj/chartmaker) 
- API [open.er-api.com](https://open.er-api.com) 

## 🚀 Como abrir o projeto

1. Acesse o [MIT App Inventor](https://ai2.appinventor.mit.edu/).
2. Vá em **Projects → Import project (.aia) from my computer**.
3. Selecione o arquivo `.aia` deste repositório.
4. Para instalar no celular, use **Build → Android App (.apk)**.

## ⚠️ Observações

- Para usar o app com seus próprios dados, crie um **Realtime Database** no [Firebase](https://firebase.google.com/) e informe a URL no componente `FirebaseDB1` de cada tela.
- O app não tem contas de usuário, então os dados não são separados por pessoa.
- A tela de login é apenas visual: o app ainda não valida usuário nem senha.
- Ao abrir o projeto, o App Inventor gera um novo token do Firebase automaticamente.

## Autor
- **Matheus Saraiva**
