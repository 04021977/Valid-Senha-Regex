// # Valid-Senha-Regex
// Aplicação simples para validar uma senha usando expressões regulares

function validarSenha(senha) {
  if (senha.length < 8) {
    return "A senha deve ter no mínimo 8 caracteres.";
  }

  if (!/[A-Z]/.test(senha)) {
    return "A senha deve conter pelo menos uma letra maiúscula.";
  }

  if (!/[a-z]/.test(senha)) {
    return "A senha deve conter pelo menos uma letra minúscula.";
  }

  if (!/\d/.test(senha)) {
    return "A senha deve conter pelo menos um número.";
  }

  if (!/[@#$%&*]/.test(senha)) {
    return "A senha deve conter pelo menos um caractere especial (ex: @, #, $, %, &, *).";
  }

  return "Senha válida";

}

// Exemplos de uso:
console.log(validarSenha("abc123")); // "A senha deve ter no mínimo 8 caracteres."
console.log(validarSenha("Abcdefg1")); // "A senha deve conter pelo menos um caractere especial..."
console.log(validarSenha("Abcdefg1#")); // "Senha válida"
console.log(validarSenha("Abcdefg1@9K")); // "Senha válida"
