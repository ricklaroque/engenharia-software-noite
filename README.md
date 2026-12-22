# Simulador de veículo em TypeScript

Exercício em grupo da disciplina de Engenharia de Software II, feito em abril de 2025. Dividimos o trabalho em branches e integramos cada parte por pull request.

O programa roda no terminal. Ele pede os dados de um veículo (marca, modelo, potência, cilindros e número de marchas) e mostra um menu de ações.

## Situação

- [x] Criar o veículo a partir da classe `Veiculo`
- [x] Acelerar, com cálculo a partir da potência
- [x] Mostrar os dados do veículo ao sair
- [ ] Frear
- [ ] Subir e descer marcha
- [ ] Mostrar os dados pelo menu

O veículo começa em ponto morto e só acelera com uma marcha engatada. Como a troca de marchas não foi feita, a opção de acelerar ainda não muda a velocidade.

## Como rodar

```bash
cd POOM2024.2
npm install
npx ts-node index.ts
```

## Integrantes

Henrique Laroque, Adriel Martins, Derick Laroque e Wesley Santos
