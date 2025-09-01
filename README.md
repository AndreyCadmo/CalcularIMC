# Calcular IMC

Um projeto Java simples que calcula o **Índice de Massa Corporal (IMC)** com base no peso e altura informados pelo usuário.  
O resultado é exibido junto com a classificação correspondente.

## Conteúdo

- `src/main/java/com/andreycadmo/calcularimc/...`: código-fonte Java principal.
- `.gitignore`: arquivos e pastas excluídas do controle de versão.
- `pom.xml`: arquivo de configuração Maven.

## Funcionalidades

- Recebe peso e altura do usuário.
- Calcula o IMC usando a fórmula:
- IMC = peso / (altura * altura)
- Exibe o resultado do IMC.
- Mostra a categoria do usuário de acordo com a tabela da OMS:
- Abaixo do peso
- Peso normal
- Sobrepeso
- Obesidade

## Pré-requisitos

- Java Development Kit (JDK) 8 ou superior.
- Apache Maven instalado.

## Como executar

1. Clone o repositório:
```
git clone https://github.com/AndreyCadmo/CalcularIMC.git
```
2. Acesse a pasta:
```
cd CalcularIMC
``` 
3. Compile o projeto:
```
mvn compile
```
4. Execute o programa:
```
mvn exec:java -Dexec.mainClass="com.andreycadmo.calcularimc.Main"
```
## Estrutura do projeto
```
CalcularIMC/
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── andreycadmo/
│                   └── calcularimc/
│                       └── Main.java
├── .gitignore
└── pom.xml
```

## Contribuições

Contribuições são bem-vindas!
Abra uma issue para discutir melhorias ou envie um pull request.

## Licença

Este projeto está sob a licença MIT.
