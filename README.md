# Calculadora de Férias

Calcula quanto guardar do pagamento de férias para os meses seguintes e quanto do 1/3 de férias pode ser usado.

## Privacidade

- Toda a conta é feita no navegador de quem usa.
- A página não tem servidor, banco de dados, cookies, analytics nem fontes ou scripts de terceiros.
- Nenhum valor digitado é enviado ou salvo. Ao fechar a página, os valores somem.
- O `sw.js` guarda só os arquivos da página, para ela abrir sem internet.

Para conferir: abra a página, ligue o modo avião e faça o cálculo.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | A página inteira: tela, cálculo e geração do PDF |
| `sw.js` | Faz a página funcionar offline |
| `manifest.webmanifest` | Permite "Adicionar à tela inicial" |
| `icon-*.png`, `apple-touch-icon.png` | Ícones |

## Cálculo

1. Fator líquido = Salário líquido ÷ Proventos
2. Valor do dia = FERIAS ÷ dias de férias
3. Guardar (por mês) = valor do dia × dias no mês × fator
4. 1/3 livre = 1/3 DE FERIAS × fator

Os centavos de arredondamento vão para o último mês, para que a soma sempre bata com o salário líquido.
