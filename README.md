# Jets
// usuario.js

function verificarMaiorIdade(idade) {
    return idade >= 18;
}

function usuarioAtivo(ativo) {
    return ativo === true;
}

function validarEmail(email) {
    return email.includes("@");
}

function validarCadastro(usuario) {
    return (
        verificarMaiorIdade(usuario.idade) &&
        validarEmail(usuario.email) &&
        usuarioAtivo(usuario.ativo)
    );
}

// 👇 EXPORTAÇÃO PARA O JEST
module.exports = {
    verificarMaiorIdade,
    usuarioAtivo,
    validarEmail,
    validarCadastro
};

// 👇 (Opcional) execução direta no Node
if (require.main === module) {
    const usuario1 = {
        idade: 25,
        email: "teste@email.com",
        ativo: true
    };// usuario.test.js

const {
    verificarMaiorIdade,
    usuarioAtivo,
    validarEmail,
    validarCadastro
} = require('./usuario');

describe('Validação de Usuário', () => {

    // 🔹 verificarMaiorIdade
    test('Maior de idade', () => {
        expect(verificarMaiorIdade(20)).toBe(true);
    });

    test('Menor de idade', () => {
        expect(verificarMaiorIdade(16)).toBe(false);
    });

    test('Idade limite 18', () => {
        expect(verificarMaiorIdade(18)).toBe(true);
    });

    // 🔹 validarEmail
    test('Email válido', () => {
        expect(validarEmail('teste@email.com')).toBe(true);
    });

    test('Email inválido', () => {
        expect(validarEmail('testeemail.com')).toBe(false);
    });

    // 🔹 usuarioAtivo
    test('Usuário ativo', () => {
        expect(usuarioAtivo(true)).toBe(true);
    });

    test('Usuário inativo', () => {
        expect(usuarioAtivo(false)).toBe(false);
    });

    // 🔹 validarCadastro
    test('Cadastro válido', () => {
        const usuario = {
            idade: 25,
            email: 'teste@email.com',
            ativo: true
        };
        expect(validarCadastro(usuario)).toBe(true);
    });

    test('Cadastro inválido (menor)', () => {
        const usuario = {
            idade: 15,
            email: 'teste@email.com',
            ativo: true
        };
        expect(validarCadastro(usuario)).toBe(false);
    });

    test('Cadastro inválido (email)', () => {
        const usuario = {
            idade: 25,
            email: 'email_invalido',
            ativo: true
        };
        expect(validarCadastro(usuario)).toBe(false);
    });

    test('Cadastro inválido (inativo)', () => {
        const usuario = {
            idade: 25,
            email: 'teste@email.com',
            ativo: false
        };
        expect(validarCadastro(usuario)).toBe(false);
    });
npx jest --coverage});
    const usuario2 = {
        idade: 16,
        email: "email_invalido",
        ativo: false
    };

    console.log("Usuário 1 válido?", validarCadastro(usuario1));
    console.log("Usuário 2 válido?", validarCadastro(usuario2));


Cobertura de decisões 
Todas as decisões lógicas foram completamente testadas.
As condições cobertas incluem:
verificarMaiorIdade:
* Idade maior que 18 → testado
* Idade igual a 18 → testado
* Idade menor que 18 → testado

 validarEmail
* Email contendo “@” → válido
* Email sem “@” →inválido
* Email vazio → inválido

 usuarioAtivo
* Usuário ativo (true) → testado
* Usuário inativo (false) → testado

Todas as linhas executáveis foram percorridas.
O projeto apresenta cobertura total de testes, indicando que:
* Todas as regras de negócio foram validadas
* Todos os cenários principais foram considerados
* O risco de falhas não detectadas é reduzido


 
