#  App Meu Combustível

Aplicativo mobile desenvolvido com **.NET MAUI** que calcula qual combustível compensa mais abastecer — **etanol** ou **gasolina** — com base nos preços informados pelo usuário.

---

##  Funcionamento do App

A lógica é simples e baseada na regra clássica de eficiência dos combustíveis flex:

1. O usuário informa o **preço do Etanol** e o **preço da Gasolina**
2. Ao clicar em **Calcular**, o app aplica a regra dos 70%:
   - Se o preço do etanol for **maior que 70% do preço da gasolina** → **Gasolina compensa mais**
   - Caso contrário → **Etanol compensa mais**
3. O resultado é exibido em um **alerta** na tela

### Exemplo prático:
| Etanol | Gasolina | 70% da Gasolina | Resultado              |
|--------|----------|-----------------|------------------------|
| R$ 3,50 | R$ 5,50 | R$ 3,85        |  Etanol compensa      |
| R$ 4,00 | R$ 5,00 | R$ 3,50        |  Gasolina compensa    |

---

##  Estrutura do Projeto

```
AppMeuCombustivel/
├── MainPage.xaml        # Interface com os campos de entrada e botão
├── MainPage.xaml.cs     # Lógica de cálculo do combustível mais barato
├── AppShell.xaml        # Navegação do app
├── App.xaml.cs          # Configuração da janela (tamanho fixo)
├── MauiProgram.cs       # Inicialização do app
└── Resources/
    ├── Styles/          # Cores e estilos globais
    └── Fonts/           # OpenSans
```

---

##  Conteúdos Aprendidos

###  Layout com StackLayout
Uso do `StackLayout` para empilhar os elementos verticalmente com espaçamento uniforme e margens:

```xml
<StackLayout Spacing="10" Margin="10">
    <Label Text="Informe o preço do Etanol:" />
    <Entry x:Name="etanol" Placeholder="R$ " />
    ...
</StackLayout>
```

###  Entry — Campo de Entrada de Texto
Uso do controle `Entry` para capturar valores numéricos digitados pelo usuário, com `Placeholder` como dica visual:

```xml
<Entry x:Name="etanol" Placeholder="R$ " />
<Entry x:Name="gasolina" Placeholder="R$ " />
```

###  Conversão de String para Double
Conversão do texto digitado no `Entry` para número decimal usando `Convert.ToDouble()`:

```csharp
double preco_gasolina = Convert.ToDouble(gasolina.Text);
double preco_etanol = Convert.ToDouble(etanol.Text);
```

###  Regra de Negócio — Cálculo dos 70%
Implementação da fórmula clássica para comparar combustíveis flex:

```csharp
if (preco_etanol > (preco_gasolina * 0.7))
{
    msg = "Compensa a gasolina";
}
else
{
    msg = "Compensa o etanol";
}
```

> **Regra:** O etanol compensa quando seu preço é **igual ou inferior a 70%** do preço da gasolina, pois motores flex têm rendimento menor com etanol.

###  DisplayAlertAsync — Alerta Assíncrono
Exibição do resultado via diálogo modal assíncrono:

```csharp
await DisplayAlertAsync("Resultado:", msg, "OK");
```

###  Configuração de Tamanho de Janela
Definição de largura e altura fixas para a janela do app (útil para testes no Windows/Desktop) sobrescrevendo `CreateWindow` na classe `App`:

```csharp
protected override Window CreateWindow(IActivationState? activationState)
{
    Window w = new Window(new AppShell());
    w.Width = 350;
    w.Height = 700;
    return w;
}
```

###  Formatação de Label
Uso de propriedades de estilo no `Label` para destacar o título:

```xml
<Label Text="Qual combustível compensa mais?"
       FontSize="Medium"
       FontAttributes="Bold"
       HorizontalTextAlignment="Center" />
```

###  Controle de Versão com Git
Este projeto inclui um repositório **Git** inicializado (pasta `.git`), demonstrando o uso de controle de versão integrado ao Visual Studio. O histórico de commits registra as alterações feitas durante o desenvolvimento.

---

##  Tecnologias Utilizadas

- .NET MAUI
- C#
- XAML
- Git (controle de versão)
- Programação assíncrona (`async/await`)
