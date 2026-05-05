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

module.exports = {
    verificarMaiorIdade,
    usuarioAtivo,
    validarEmail,
    validarCadastro
};

// Execução direta
if (require.main === module) {
    const usuario1 = { idade: 25, email: "teste@email.com", ativo: true };
    const usuario2 = { idade: 16, email: "email_invalido", ativo: false };
    const {
    verificarMaiorIdade,
    usuarioAtivo,
    validarEmail,
    validarCadastro
} = require('./usuario');

describe('Testes de validação de usuário', () => {

    // Maior idade
    test('Usuário maior de idade', () => {
        expect(verificarMaiorIdade(20)).toBe(true);
    });

    test('Usuário menor de idade', () => {
        expect(verificarMaiorIdade(15)).toBe(false);
    });

    // Usuário ativo
    test('Usuário ativo', () => {
        expect(usuarioAtivo(true)).toBe(true);
    });

    test('Usuário inativo', () => {
        expect(usuarioAtivo(false)).toBe(false);
    });

    // Email
    test('Email válido', () => {
        expect(validarEmail('teste@email.com')).toBe(true);
    });

    test('Email inválido', () => {
        expect(validarEmail('testeemail.com')).toBe(false);
    });

    // Cadastro completo
    test('Cadastro válido', () => {
        const usuario = {
            idade: 25,
            email: 'teste@email.com',
            ativo: true
        };
        expect(validarCadastro(usuario)).toBe(true);
    });

    test('Cadastro inválido', () => {
        const usuario = {
            idade: 16,
            email: 'email',
            ativo: false
        };
        expect(validarCadastro(usuario)).toBe(false);
    });

});{
  "name": "exercicio-js",
  "version": "1.0.0",
  "description": "Projeto de validação de usuário com testes Jest",
  "main": "usuario.js",
  "scripts": {
    "test": "jest"
  },
  "devDependencies": {
    "jest": "^29.0.0"
  }
}    console.log("Usuário 1 válido?", validarCadastro(usuario1));
    console.log("Usuário 2 válido?", validarCadastro(usuario2));
    PASS  usuario.test.js
✓ Usuário maior de idade
✓ Usuário menor de idade
✓ Usuário ativo
✓ Email válido
✓ Cadastro válido}
